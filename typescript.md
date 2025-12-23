# Guía Profunda: TypeScript en Stack Full Stack

## 1. Interface vs Type - El Dilema Diario

### Interface

Usado principalmente para objetos y cuando necesitas extender tipos.

```typescript
// Definir la forma de un usuario
interface User {
  id: string;
  email: string;
  name: string;
  age?: number; // opcional
  readonly createdAt: Date; // no se puede modificar
}

// Extender interfaces (muy común en empresas)
interface Admin extends User {
  permissions: string[];
  role: 'admin' | 'superadmin';
}

// Las interfaces se pueden "reabrir" (útil para librerías)
interface User {
  lastLogin?: Date; // Se agrega a la interface User existente
}
```

### Type

Más flexible, puede representar cualquier cosa.

```typescript
// Union types
type Status = 'pending' | 'approved' | 'rejected';

// Intersección de tipos
type Employee = User & {
  department: string;
  salary: number;
}

// Tipos complejos
type ApiResponse<T> = {
  data: T;
  error: string | null;
  status: number;
}

// Mapear tipos
type Nullable<T> = {
  [K in keyof T]: T[K] | null;
}
```

  **En la práctica:** Usa`interface` para objetos y estructuras de datos. Usa `type` para unions, intersecciones y tipos complejos.

---

## 2. Genéricos - La Reutilización Inteligente

Los genéricos te permiten crear componentes / funciones que trabajan con múltiples tipos.

### Casos de uso común

  ```typescript
// Función genérica simple
function getFirstElement<T>(array: T[]): T | undefined {
  return array[0];
}

const firstNumber = getFirstElement([1, 2, 3]); // number
const firstString = getFirstElement(['a', 'b']); // string

// Componente genérico de lista (SÚPER común en React)
interface ListProps<T> {
  items: T[];
  renderItem: (item: T) => React.ReactNode;
  keyExtractor: (item: T) => string;
}

function List<T>({ items, renderItem, keyExtractor }: ListProps<T>) {
  return (
    <ul>
      {items.map(item => (
        <li key={keyExtractor(item)}>
          {renderItem(item)}
        </li>
      ))}
    </ul>
  );
}

// Uso:
<List
  items={users}
  renderItem={(user) => <div>{user.name}</div>}
  keyExtractor={(user) => user.id}
/>

// Estado genérico con React
interface AsyncState<T> {
  data: T | null;
  loading: boolean;
  error: string | null;
}

function useApi<T>(url: string) {
  const [state, setState] = useState<AsyncState<T>>({
    data: null,
    loading: false,
    error: null
  });
  
  // ... lógica de fetch
  
  return state;
}

// Uso:
const { data, loading, error } = useApi<User[]>('/api/users');
```

### Genéricos con restricciones

  ```typescript
// Solo acepta objetos con id
function findById<T extends { id: string }>(items: T[], id: string): T | undefined {
  return items.find(item => item.id === id);
}

// Restricción múltiple
interface Identifiable {
  id: string;
}

interface Timestamped {
  createdAt: Date;
}

function sortByDate<T extends Identifiable & Timestamped>(items: T[]): T[] {
  return [...items].sort((a, b) => 
    b.createdAt.getTime() - a.createdAt.getTime()
  );
}
```

---

## 3. Utility Types - Tus Mejores Amigos

TypeScript incluye tipos de utilidad que transforman tipos existentes.

### Partial<T>

Hace todas las propiedades opcionales.

```typescript
interface User {
  id: string;
  name: string;
  email: string;
}

// Útil para actualizaciones parciales
function updateUser(id: string, updates: Partial<User>) {
  // Solo necesitas pasar las propiedades que quieres actualizar
}

updateUser('123', { name: 'Juan' }); // ✅
updateUser('123', { email: 'juan@example.com' }); // ✅
```

### Required<T>

Opuesto a Partial, hace todo obligatorio.

```typescript
interface Config {
  theme?: 'light' | 'dark';
  language?: string;
}

// En algunos contextos necesitas todo definido
const defaultConfig: Required<Config> = {
  theme: 'light',
  language: 'es'
};
```

### Pick<T, K>

Selecciona solo ciertas propiedades.

```typescript
interface User {
  id: string;
  name: string;
  email: string;
  password: string;
  role: string;
}

// Para respuestas públicas, omitimos datos sensibles
type PublicUser = Pick<User, 'id' | 'name' | 'email'>;

// Equivalente a:
// interface PublicUser {
//   id: string;
//   name: string;
//   email: string;
// }
```

### Omit<T, K>

Opuesto a Pick, excluye propiedades.

```typescript
// Más común que Pick en la práctica
type UserWithoutPassword = Omit<User, 'password'>;

// Útil para DTOs de creación (sin id)
type CreateUserDto = Omit<User, 'id'>;
```

### Record<K, T>

Crea un objeto con claves específicas.

```typescript
// Mapeo de IDs a objetos
type UserMap = Record<string, User>;

const users: UserMap = {
  '123': { id: '123', name: 'Ana', email: 'ana@example.com' },
  '456': { id: '456', name: 'Luis', email: 'luis@example.com' }
};

// Estados de formulario
type FormErrors = Record<keyof User, string>;

const errors: FormErrors = {
  id: '',
  name: 'Nombre es requerido',
  email: 'Email inválido',
  // ... resto de campos
};
```

### ReturnType<T>

Extrae el tipo de retorno de una función.

```typescript
function getUser() {
  return {
    id: '123',
    name: 'Carlos',
    email: 'carlos@example.com'
  };
}

// Obtiene el tipo sin duplicar código
type User = ReturnType<typeof getUser>;
```

---

## 4. Union Types y Literals - Control de Estados

### Union Types

  ```typescript
// Estados de carga típicos
type LoadingState = 'idle' | 'loading' | 'success' | 'error';

function MyComponent() {
  const [status, setStatus] = useState<LoadingState>('idle');
  
  // TypeScript sabe que solo puede ser uno de estos valores
  setStatus('loading'); // ✅
  setStatus('completed'); // ❌ Error
}

// Múltiples tipos
type ID = string | number;

function getUserById(id: ID): User {
  // Puede recibir "123" o 123
}

// Discriminated Unions (MUY importante)
type ApiResponse<T> = 
  | { status: 'success'; data: T }
  | { status: 'error'; error: string }
  | { status: 'loading' };

function handleResponse<T>(response: ApiResponse<T>) {
  // TypeScript infiere el tipo según el status
  if (response.status === 'success') {
    console.log(response.data); // ✅ TypeScript sabe que existe
  } else if (response.status === 'error') {
    console.log(response.error); // ✅ TypeScript sabe que existe
  }
}
```

### Pattern Matching con Unions

  ```typescript
type Shape = 
  | { kind: 'circle'; radius: number }
  | { kind: 'rectangle'; width: number; height: number }
  | { kind: 'square'; size: number };

function calculateArea(shape: Shape): number {
  switch (shape.kind) {
    case 'circle':
      return Math.PI * shape.radius ** 2;
    case 'rectangle':
      return shape.width * shape.height;
    case 'square':
      return shape.size ** 2;
  }
}
```

---

## 5. Async / Await con Promises

En full stack, TODO es asíncrono.

### Tipado básico

  ```typescript
// Función asíncrona simple
async function fetchUser(id: string): Promise<User> {
  const response = await fetch(`/ api / users / ${ id } `);
  const data = await response.json();
  return data;
}

// Con manejo de errores
async function fetchUserSafe(id: string): Promise<User | null> {
  try {
    const response = await fetch(`/ api / users / ${ id } `);
    if (!response.ok) {
      throw new Error('User not found');
    }
    return await response.json();
  } catch (error) {
    console.error(error);
    return null;
  }
}
```

### Custom Hook asíncrono(React)

  ```typescript
interface UseAsyncResult<T> {
  data: T | null;
  loading: boolean;
  error: Error | null;
  refetch: () => Promise<void>;
}

function useAsync<T>(
  asyncFunction: () => Promise<T>
): UseAsyncResult<T> {
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<Error | null>(null);

  const execute = async () => {
    setLoading(true);
    setError(null);

    try {
      const result = await asyncFunction();
      setData(result);
    } catch (err) {
      setError(err instanceof Error ? err : new Error('Unknown error'));
    } finally {
      setLoading(false);
    }
  };

  useEffect(() => {
    execute();
  }, []);

  return { data, loading, error, refetch: execute };
}

// Uso:
function UserProfile({ userId }: { userId: string }) {
  const { data, loading, error } = useAsync(
    () => fetchUser(userId)
  );

  if (loading) return <div>Cargando...</div>;
  if (error) return <div>Error: {error.message}</div>;
  if (!data) return null;

  return <div>{data.name}</div>;
}
```

#### Anatomía del Hook `useAsync`

Este hook es un patrón fundamental en React + TypeScript para manejar operaciones asíncronas. Vamos a desglosar cada parte:

**El Estado con Discriminated Union implícito:**
```typescript
interface UseAsyncResult<T> {
  data: T | null;
  loading: boolean;
  error: Error | null;
  refetch: () => Promise<void>;
}
```

- `data: T | null` - Aquí `T` es el tipo genérico. Si pasas `User[]`, `data` es `User[] | null`
- El patrón de tres estados (`data`, `loading`, `error`) representa el triángulo de estado asíncrono:
  - `loading: true` → peticón en curso
  - `error: Error` → algo falló
  - `data: T` → éxito, tenemos datos

**Cómo TypeScript infiere el genérico T:**
```typescript
function useAsync<T>(
  asyncFunction: () => Promise<T>  // ← T viene de aquí
): UseAsyncResult<T>                // ← T fluye hacia acá
```

Flujo de tipos:
1. Usuario llama: `useAsync(() => fetchUser(userId))`
2. `fetchUser(userId)` retorna `Promise<User>`
3. TypeScript infiere `T = User` (porque la función retorna `Promise<User>`)
4. El resultado completo es `UseAsyncResult<User>`

**El genérico puede ser explícito o inferido:**
```typescript
// Inferido automáticamente (recomendado cuando es claro)
const { data } = useAsync(() => fetchUser(userId));
// data es User | null

// Explícito (cuando la inferencia falla)
const { data } = useAsync<User[]>(() => fetch('/api/users').then(r => r.json()));
// data es User[] | null, aunque fetch().then() normalmente inferiría any
```

#### Manejo de Errores con Type Guards

```typescript
} catch (err) {
  setError(err instanceof Error ? err : new Error('Unknown error'));
}
```

**¿Por qué `err instanceof Error`?**

`catch` captura `unknown` en TypeScript (a diferencia de JavaScript puro donde captura `any`). Esto es por seguridad:

- El error podría ser: `Error`, `string`, `number`, un objeto custom, o `undefined`
- TypeScript no asume que `err` tiene `.message`
- `instanceof Error` es un type guard:
  ```typescript
  if (err instanceof Error) {
    // TypeScript sabe que err es Error aquí
    console.log(err.message); // ✅ .message existe
    console.log(err.stack);   // ✅ .stack existe
  }
  ```

#### El patrón de los tres estados en UI

```typescript
if (loading) return <div>Cargando...</div>;
if (error) return <div>Error: {error.message}</div>;
if (!data) return null;
return <div>{data.name}</div>;
```

Este patrón usa narrowing progresivo:

1. Primero verifica `loading` - si es `true`, el resto no se ejecuta (early return)
2. Si no está cargando, verifica `error` - si existe, retorna error
3. Si no hay error y no está cargando, verifica `!data`
4. Si pasamos todo, `data` **definitivamente existe** (TypeScript lo sabe)

**Narrowing que TypeScript aplica:**
```typescript
// Después de `if (loading) return`
// loading es false aquí

// Después de `if (error) return`
// error es null aquí

// Después de `if (!data) return`
// data NO es null aquí, es T
return <div>{data.name}</div>;
//              ^^^^
// TypeScript sabe que .name existe (si T tiene .name)
```

#### Problemas Resueltos por este Patrón

**1. Race Conditions:**

```typescript
// ❌ PROBLEMA: Si fetchUser tarda más que el desmontaje del componente
useEffect(() => {
  fetchUser(userId).then(setData); // ¡Error si el componente se desmontó!
}, [userId]);

// ✅ SOLUCIÓN: El hook usa un patrón más robusto
const execute = async () => {
  setLoading(true);
  try {
    const result = await asyncFunction();
    setData(result);
  } finally {
    setLoading(false);
  }
};
```

Pero incluso esto no es perfecto. La solución completa requiere un flag `mounted`:

```typescript
function useAsync<T>(asyncFunction: () => Promise<T>) {
  const mountedRef = useRef(true); // ← Flag para saber si el componente sigue montado

  useEffect(() => {
    return () => { mountedRef.current = false; }; // ← Cleanup
  }, []);

  const execute = async () => {
    setLoading(true);
    try {
      const result = await asyncFunction();
      if (mountedRef.current) { // ← Solo actualizar si seguimos montados
        setData(result);
      }
    } catch (err) {
      if (mountedRef.current) {
        setError(err instanceof Error ? err : new Error('Unknown error'));
      }
    } finally {
      if (mountedRef.current) {
        setLoading(false);
      }
    }
  };

  // ...
}
```

**2. Stale State (estado obsoleto):**

```typescript
// ❌ Si asyncFunction usa variables externas, pueden estar obsoletas
useAsync(() => fetchUser(userId)); // ¿Qué pasa si userId cambia?

// ✅ La versión completa usaría dependencias
useEffect(() => {
  execute();
}, [execute]); // ← execute debe estar en useCallback con sus dependencias
```

#### Comparación con Librerías de Estado

| Característica | `useAsync` (manual) | TanStack Query | SWR |
|---|---|---|---|
| **Caching** | ❌ No | ✅ Automático | ✅ Automático |
| **Deduplication** | ❌ No | ✅ Sí | ✅ Sí |
| **Stale-while-revalidate** | ❌ No | ✅ Sí | ✅ Sí |
| **Polling/Refetching** | ❌ Manual | ✅ Integrado | ✅ Integrado |
| **Control total** | ✅ Sí | ⚠️ Limitado | ⚠️ Limitado |
| **Bundle size** | 🟢 ~0KB | 🟡 ~13KB | 🟡 ~11KB |

**Cuándo usar cada uno:**

- **`useAsync` (manual)**: Cuando necesitas control total, learning, o projects pequeños
- **TanStack Query**: Para aplicaciones con cache, deduplication, y revalidación
- **SWR**: Similar a TanStack Query, pero con API más simple

---

## 6. React: Props y Eventos

### Tipado de Props

  ```typescript
// Props básicas
interface ButtonProps {
  label: string;
  onClick: () => void;
  variant?: 'primary' | 'secondary';
  disabled?: boolean;
}

function Button({ label, onClick, variant = 'primary', disabled }: ButtonProps) {
  return (
    <button
      onClick={onClick}
      disabled={disabled}
      className={variant}
    >
      {label}
    </button>
  );
}
```

#### Anatomía de `ButtonProps`

**1. `onClick: () => void` - ¿Por qué no `Function`?**

```typescript
// ❌ MAL - Function es demasiado genérico
onClick: Function;

// ✅ BIEN - Especifica parámetros y retorno
onClick: () => void;

// ❌ Tampoco usar el tipo global Function
const fn: Function = () => {};
fn.anything(); // TypeScript no previene errores

// ✅ Usa tipos de función específicos
const handler: () => void = () => {};
handler.anything(); // ❌ Error, TypeScript lo previene
```

`Function` incluye cualquier función imaginable, incluso las que retornan valores o toman parámetros arbitrarios. `() => void` es exacto:
- No toma parámetros
- Puede retornar cualquier cosa ( TypeScript ignora el valor de retorno)

**Tipos de función comunes:**
```typescript
() => void           // Sin parámetros
(event: Event) => void  // Un parámetro
(a: number, b: number) => number  // Parámetros y retorno
(...args: string[]) => void  // Rest parameters
```

**2. `variant?: 'primary' | 'secondary'` - Union Types de Strings Literales**

```typescript
variant?: 'primary' | 'secondary'  // ← Esto es un "literal union type"
```

- `?` hace la propiedad opcional
- `'primary' | 'secondary'` significa: solo puede ser exactamente 'primary' o 'secondary'
- En tiempo de ejecución, esto es solo un `string`
- En tiempo de compilación, TypeScript valida que sea uno de esos valores exactos

**Por qué es mejor que `string`:**
```typescript
// ❌ Con string - permite cualquier valor
interface ButtonProps {
  variant: string;
}
<Button variant="primary" />     // ✅
<Button variant="invalid" />     // ✅ TypeScript NO previene el error
<Button variant={123} />          // ❌ Error, pero solo porque 123 no es string

// ✅ Con literal union - solo valores válidos
interface ButtonProps {
  variant?: 'primary' | 'secondary';
}
<Button variant="primary" />     // ✅
<Button variant="invalid" />     // ❌ Error de TypeScript en tiempo de compilación
```

**3. TypeScript valida las props en tiempo de compilación:**

```typescript
// En JSX:
<Button
  label="Click me"
  onClick={() => console.log('clicked')}
  variant="primary"
  disabled={false}
/>

// TypeScript ve esto como:
Button({
  label: "Click me",      // ✅ string
  onClick: () => {},      // ✅ función sin params, retorna void
  variant: "primary",     // ✅ uno de ['primary', 'secondary']
  disabled: false         // ✅ boolean
})

// Si cometes un error:
<Button label={123} />    // ❌ Error: label debe ser string, no number
<Button variant="error" /> // ❌ Error: "error" no está en 'primary' | 'secondary'
<Button />                 // ❌ Error: label es requerido (no tiene ?)
```

// Props con children
interface CardProps {
  title: string;
  children: React.ReactNode;
}

function Card({ title, children }: CardProps) {
  return (
    <div>
      <h2>{title}</h2>
      {children}
    </div>
  );
}
```

#### Deep Dive: `React.ReactNode`

`React.ReactNode` es un tipo que representa **cualquier cosa** que React puede renderizar.

```typescript
// Definición simplificada de ReactNode:
type ReactNode =
  | ReactElement
  | string
  | number
  | ReactFragment
  | ReactPortal
  | boolean
  | null
  | undefined;
```

**Qué incluye exactamente:**
```typescript
function Demo() {
  // Todos estos son ReactNode válidos:

  const elements: React.ReactNode = (
    // 1. JSX Elements (ReactElement)
    <div>Hello</div>
  );

  const strings: React.ReactNode = "Hello"; // 2. Strings

  const numbers: React.ReactNode = 42; // 3. Numbers

  const fragments: React.ReactNode = (
    // 4. Fragments
    <>
      <span>A</span>
      <span>B</span>
    </>
  );

  const arrays: React.ReactNode = [ // 5. Arrays de ReactNode
    <div>A</div>,
    "text",
    42
  ];

  const conditionals: React.ReactNode = true && <div>shown</div>; // 6. Booleanos

  const nullable: React.ReactNode = null; // 7. null
  const undefinedNode: React.ReactNode = undefined; // 8. undefined

  return null;
}
```

**ReactNode vs JSX.Element:**

```typescript
// JSX.Element - representa SOLO un elemento JSX (no strings, numbers, etc.)
const element: JSX.Element = <div>Hello</div>;
const stringAsElement: JSX.Element = "Hello"; // ❌ Error

// React.ReactNode - representa CUALQUIER cosa renderizable
const node: React.ReactNode = <div>Hello</div>;
const stringAsNode: React.ReactNode = "Hello"; // ✅ Válido

// Prácticamente, USA React.ReactNode para children:
interface Props {
  children: React.ReactNode; // ✅ Flexible - acepta strings, elementos, arrays
  // children: JSX.Element; // ❌ Demás restrictivo
}
```

**Patrones comunes con children:**
```typescript
// 1. Children requerido (no opcional)
interface CardProps {
  children: React.ReactNode; // ❌ No tiene ?
}
<Card>必需</Card> // ✅
<Card />         // ❌ Error, children es requerido

// 2. Children opcional
interface CardProps {
  children?: React.ReactNode; // ✅ Tiene ?
}
<Card>必需</Card> // ✅
<Card />         // ✅, children es undefined

// 3. Children con estructura específica (pattern: "compound component")
interface LayoutProps {
  header?: React.ReactNode;
  children: React.ReactNode;
  footer?: React.ReactNode;
}

function Layout({ header, children, footer }: LayoutProps) {
  return (
    <div>
      {header && <header>{header}</header>}
      <main>{children}</main>
      {footer && <footer>{footer}</footer>}
    </div>
  );
}
```

**Render Props vs Children:**
```typescript
// Children tradicional:
<DataFetcher>{data => <Display data={data} />}</DataFetcher>

// Render prop:
<DataFetcher render={data => <Display data={data} />} />

// ¿Cuál usar? Ambos son equivalentes en potencia.
// Children es más "React-ish" y legible para este caso.
```

**Props con función children (render props):**
```typescript
interface DataFetcherProps {
  children: (data: DataType) => React.ReactNode;
  //                  ^^^^ función que recibe data y retorna algo renderizable
}

// Uso:
<DataFetcher>
  {(data) => (
    <div>Count: {data.count}</div>
    //  ^^^^ data está tipada como DataType
  )}
</DataFetcher>
```

// Props con tipo genérico
interface SelectProps<T> {
  options: T[];
  value: T;
  onChange: (value: T) => void;
  getLabel: (option: T) => string;
  getValue: (option: T) => string;
}

function Select<T>({ options, value, onChange, getLabel, getValue }: SelectProps<T>) {
  return (
    <select
      value={getValue(value)}
      onChange={(e) => {
        const selected = options.find(opt => getValue(opt) === e.target.value);
        if (selected) onChange(selected);
      }}
    >
      {options.map(option => (
        <option key={getValue(option)} value={getValue(option)}>
          {getLabel(option)}
        </option>
      ))}
    </select>
  );
}
```

#### Anatomía del Componente Genérico `<Select<T>>`

**1. Por qué el genérico está en el componente, no en las props:**

```typescript
// ✅ CORRECTO - El genérico está en la función componente
function Select<T>({ options, value, onChange, getLabel, getValue }: SelectProps<T>) {
  //            ^
  // T se define aquí, en la función, no en la interface

interface SelectProps<T> {
  //                     ^
  // T es un "parámetro de tipo" que se inyecta desde la función
  options: T[];
  value: T;
  onChange: (value: T) => void;
  //            ^^^^
  // T se usa dentro de la interface
}
```

**El flujo de tipos:**
```
1. Usuario usa: <Select options={users} ... />
   ↑
   TypeScript infiere T = User

2. El genérico fluye a SelectProps<User>:
   SelectProps<User> = {
     options: User[];
     value: User;
     onChange: (value: User) => void;
     getLabel: (option: User) => string;
     getValue: (option: User) => string;
   }

3. Cada uso de T es reemplazado por User:
   options: T[]           →  options: User[]
   value: T               →  value: User
   onChange: (value: T)   →  onChange: (value: User)
   getLabel: (option: T)  →  getLabel: (option: User)
   getValue: (option: T) →  getValue: (option: User)
```

**2. Cómo TypeScript infiere T automáticamente:**

```typescript
interface User {
  id: string;
  name: string;
  email: string;
}

const users: User[] = [
  { id: '1', name: 'Juan', email: 'juan@example.com' },
  { id: '2', name: 'Ana', email: 'ana@example.com' }
];

// TypeScript ve que options es User[]
// ↓ infiere
// T = User

<Select
  options={users}           // TypeScript infiere T = User de aquí
  value={users[0]}          // value debe ser User ✅
  onChange={(user) => {     // user está tipado como User ✅
    console.log(user.email); // TypeScript sabe que .email existe
  }}
  getLabel={(user) => user.name} // ✅ user es User, tiene .name
  getValue={(user) => user.id}   // ✅ user es User, tiene .id
/>
```

**3. Inferencia explícita vs automática:**

```typescript
// Inferencia automática (cuando es clara)
<Select
  options={users}
  value={selectedUser}
  onChange={handleChange}
  getLabel={u => u.name}
  getValue={u => u.id}
/>
// TypeScript infiere T = User sin problemas

// Inferencia explícita (cuando falla la automática)
<Select<User>
  options={userObject as any} // Si esto es any, TypeScript no puede inferir
  value={selectedUser}
  onChange={handleChange}
  getLabel={u => u.name}
  getValue={u => u.id}
/>
// <User> le dice a TypeScript: "usa User como T"
```

**4. Por qué se necesitan getLabel y getValue:**

```typescript
// ❌ PROBLEMA: Si intentamos acceder a propiedades directamente:
<Select<User>
  options={users}
  value={users[0]}
  onChange={handleChange}
/>

function Select<T>({ options, value, onChange }: SelectProps<T>) {
  return (
    <select>
      {options.map(option => (
        <option value={option.id}>
          {option.name}
          //    ^^^^^^^^ Error: T no tiene .id ni .name
          //    TypeScript solo sabe que es T, nada más
        </option>
      ))}
    </select>
  );
}

// ✅ SOLUCIÓN: Usamos funciones callback que conocen el tipo real:
interface SelectProps<T> {
  options: T[];
  value: T;
  onChange: (value: T) => void;
  getLabel: (option: T) => string;  // ← Usuario provee cómo convertir T a string
  getValue: (option: T) => string;  // ← Usuario provee cómo obtener el valor
}
```

**Este patrón le permite al componente ser genérico sin saber nada sobre T:**
```typescript
// Para usuarios:
<Select
  options={users}
  getLabel={u => u.name}  // Cómo mostrar un User
  getValue={u => u.id}    // Cómo identificar un User
/>

// Para productos:
interface Product {
  sku: string;
  title: string;
  price: number;
}

<Select<Product>
  options={products}
  getLabel={p => `${p.title} - $${p.price}`} // Cómo mostrar un Product
  getValue={p => p.sku}                      // Cómo identificar un Product
/>

// Para strings simples:
<Select<string>
  options={['red', 'green', 'blue']}
  getLabel={color => color}  // identity function
  getValue={color => color}  // identity function
/>
```

**5. El cambio en onChange - type narrowing:**

```typescript
onChange={(e) => {
  // e.target.value es SIEMPRE string (HTML select siempre retorna string)
  const selected = options.find(opt => getValue(opt) === e.target.value);
  //                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  // Comparamos strings con getValue(opt) que retorna string
  if (selected) onChange(selected);
  //            ^^^^^^^^^^
  // selected es T | undefined
  // onChange espera T, así que verificamos que selected existe
}}
```

**Patrones alternativos:**

```typescript
// Alternativa 1: Key-value mapping (para cuando quieres usar un objeto como lookup)
interface SelectProps<T> {
  options: T[];
  selectedKey: string; // Usamos el key para seleccionar, no el objeto completo
  onSelect: (option: T) => void;
  getLabel: (option: T) => string;
  getKey: (option: T) => string;
}

// Alternativa 2: Index signature (cuando todas las opciones tienen el mismo tipo de key)
interface SelectProps<T extends { id: string }> {
  options: T[];
  selectedId: string;
  onSelect: (option: T) => void;
  renderLabel?: (option: T) => React.ReactNode;
}

// Ahora T está restringido: debe tener { id: string }
<Select<User>
  options={users}
  selectedId="123"
  onSelect={handleSelect}
  // No necesitamos getKey porque T.id siempre existe
/>
```

### Eventos comunes

  ```typescript
// Eventos de formulario
function LoginForm() {
  const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    // ...
  };

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    console.log(e.target.value);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input type="text" onChange={handleChange} />
    </form>
  );
}

// Eventos de mouse
const handleClick = (e: React.MouseEvent<HTMLButtonElement>) => {
  console.log(e.clientX, e.clientY);
};

// Eventos de keyboard
const handleKeyDown = (e: React.KeyboardEvent<HTMLInputElement>) => {
  if (e.key === 'Enter') {
    // ...
  }
};
```

#### El Sistema de Eventos de React

**React Synthetic Events vs Eventos Nativos del DOM**

React envuelve los eventos nativos del navegador en "Synthetic Events". Esto es para:
1. **Cross-browser consistency**: Comportamiento idéntico en todos los navegadores
2. **Performance**: Event delegation optimizado

```typescript
// Evento nativo del DOM (sin React):
document.querySelector('button').addEventListener('click', (e) => {
  // e es MouseEvent del DOM
  console.log(e instanceof MouseEvent); // ✅ true
});

// Evento de React:
<button onClick={(e) => {
  // e es React.MouseEvent, no el MouseEvent nativo
  console.log(e instanceof MouseEvent); // ❌ false
  console.log(e.nativeEvent instanceof MouseEvent); // ✅ true - el evento nativo está aquí
}}>
```

**Por qué `React.FormEvent<HTMLFormElement>` en lugar de `Event`:**

```typescript
// ❌ Usar Event genérico:
const handleSubmit = (e: Event) => {
  e.preventDefault(); // ✅ TypeScript permite esto
  // PERO...
  console.log(e.target); // ❌ Error: Event genérico no tiene .target tipado
};

// ✅ Usar React.FormEvent:
const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {
  e.preventDefault(); // ✅
  console.log(e.target); // ✅ TypeScript sabe que e.target es HTMLFormElement
  //              ^^^^^^^^^^^^^^^^^^^^^^^^
  // React.FormEvent extiende la información del tipo de elemento
};
```

**El patrón de tipos de evento en React:**
```typescript
React.{TipoDeEvento}<{TipoDeElementoDOM}>

// Ejemplos:
React.FormEvent<HTMLFormElement>    // Formulario
React.ChangeEvent<HTMLInputElement>  // Input
React.MouseEvent<HTMLButtonElement>  // Botón
React.KeyboardEvent<HTMLInputElement> // Teclado
React.FocusEvent<HTMLInputElement>   // Focus/blur
React.DragEvent<HTMLDivElement>     // Drag & Drop
```

#### Anatomía de TypeScript en Eventos

**1. `React.ChangeEvent<HTMLInputElement>` - ¿Qué contiene?**

```typescript
interface ChangeEvent<T = Element> extends SyntheticEvent<T, NativeInputEvent> {
  target: EventTarget & T;
  //         ^^^^^^^^^^^^^^^^
  // target está tipado como el tipo de elemento específico

  // Para inputs, también tiene:
  currentTarget: HTMLInputElement; // El elemento con el event listener
}
```

**Por qué TypeScript sabe qué propiedades tiene e.target:**
```typescript
const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
  // TypeScript sabe que e.target es EventTarget & HTMLInputElement
  // Por lo tanto, tiene todas las propiedades de HTMLInputElement:

  console.log(e.target.value);    // ✅ string - valor del input
  console.log(e.target.checked);  // ✅ boolean - para checkbox/radio
  console.log(e.target.type);     // ✅ string - tipo del input
  console.log(e.target.name);     // ✅ string | undefined - atributo name
  console.log(e.target.id);       // ✅ string - atributo id
};
```

**2. Diferencia entre `e.target` y `e.currentTarget` (importantísima):**

```typescript
// HTML:
// <form onSubmit={handleSubmit}>
//   <input name="email" />
// </form>

const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {
  // e.target: El elemento que DISPARÓ el evento
  // e.currentTarget: El elemento que TIENE el event listener

  e.target;      // Podría ser el form, o un hijo (ej. el input si se propagó)
  e.currentTarget; // SIEMPRE es el <form>, donde pusimos onSubmit

  // ✅ Para obtener valores del formulario, usa currentTarget.elements:
  const form = e.currentTarget;
  const emailInput = form.elements.namedItem('email') as HTMLInputElement;
  console.log(emailInput.value);
};
```

**Problema común: e.target es genérico:**
```typescript
const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
  // ❌ e.target podría ser cualquier hijo del input
  e.target.value; // TypeScript permite esto PERO puede fallar en runtime

  // ✅ Usar e.currentTarget para asegurar que es el elemento correcto:
  e.currentTarget.value; // Siempre es el input
};
```

**3. Eventos con select y otros elementos:**

```typescript
// Select:
const handleSelectChange = (e: React.ChangeEvent<HTMLSelectElement>) => {
  console.log(e.target.value); // ✅ string - el valor seleccionado
  console.log(e.target.selectedIndex); // ✅ number - índice seleccionado
};

// Checkbox:
const handleCheckboxChange = (e: React.ChangeEvent<HTMLInputElement>) => {
  if (e.target.type === 'checkbox') {
    // TypeScript ya sabe que es checkbox por el tipo de evento
    console.log(e.target.checked); // ✅ boolean
  }
};

// Textarea:
const handleTextareaChange = (e: React.ChangeEvent<HTMLTextAreaElement>) => {
  console.log(e.target.value); // ✅ string
};

// File input:
const handleFileChange = (e: React.ChangeEvent<HTMLInputElement>) => {
  if (e.target.files) {
    console.log(e.target.files[0]); // ✅ File | null
    console.log(e.target.files[0].name); // ✅ string
  }
};
```

#### Casos Avanzados de Eventos

**1. Eventos en Componentes Custom:**

```typescript
// Problema: Quieres pasar un evento de un componente hijo al padre

interface ChildProps {
  onCustomEvent: (data: string) => void;
}

function Child({ onCustomEvent }: ChildProps) {
  return <button onClick={() => onCustomEvent('clicked')}>Click me</button>;
}

// Uso:
function Parent() {
  const handleChildClick = (data: string) => {
    console.log(data); // 'clicked'
  };

  return <Child onCustomEvent={handleChildClick} />;
}
```

**2. Eventos con Forwarding Refs:**

```typescript
import { forwardRef } from 'react';

interface CustomInputProps extends React.InputHTMLAttributes<HTMLInputElement> {
  label?: string;
}

const CustomInput = forwardRef<HTMLInputElement, CustomInputProps>(
  ({ label, ...props }, ref) => {
    return (
      <div>
        {label && <label>{label}</label>}
        <input ref={ref} {...props} />
        //     ^^^^ ref forwarded al input nativo
      </div>
    );
  }
);

// Uso:
function Form() {
  const inputRef = useRef<HTMLInputElement>(null);

  const focus = () => {
    inputRef.current?.focus(); // ✅ Funciona, ref es forwarded
  };

  return (
    <>
      <CustomInput ref={inputRef} label="Name" />
      <button onClick={focus}>Focus</button>
    </>
  );
}
```

**3. Eventos Genéricos:**

```typescript
// Si quieres crear un componente que acepta cualquier tipo de evento:

interface GenericButtonProps<T extends React.ElementType> {
  as?: T;  // El tipo de elemento HTML a renderizar
  onClick?: React.MouseEventHandler<React.ElementRef<T>>;
}

// Ejemplo de uso:
<GenericButton as="button" onClick={handler} /> // onClick es React.MouseEventHandler<HTMLButtonElement>
<GenericButton as="a" onClick={handler} />      // onClick es React.MouseEventHandler<HTMLAnchorElement>

// NOTA: Esto es avanzado y requiere React.ElementRef que es más complejo
```

**4. Type Guards para Eventos:**

```typescript
// A veces necesitas verificar el tipo específico de evento:

const handleEvent = (e: React.SyntheticEvent) => {
  // e es el tipo base de todos los eventos React

  if (e.type === 'click') {
    // TypeScript aún no sabe que es MouseEvent
    console.log((e as React.MouseEvent).clientX);
    //                              ^^^^^^^^^^^^^^^
    // Type assertion (no ideal pero necesario a veces)
  }

  // Mejor: separar los handlers
};
```

**5. Eventos en Formularios Completos:**

```typescript
function ContactForm() {
  const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault();

    // Acceder a todos los campos del formulario:
    const form = e.currentTarget;
    const formData = new FormData(form);

    // FormData es genérico, pero TypeScript tiene un helper:
    const data = Object.fromEntries(formData) as Record<string, string>;

    console.log(data); // { email: '...', message: '...' }
  };

  return (
    <form onSubmit={handleSubmit}>
      <input name="email" type="email" required />
      <textarea name="message" required />
      <button type="submit">Send</button>
    </form>
  );
}
```

**Tabla de Referencia de Tipos de Evento:**

| Tipo de Evento | Tipo en React | Elemento DOM | Propiedades Clave |
|---|---|---|---|
| Click | `React.MouseEvent` | `HTMLElement` | `clientX`, `clientY`, `button` |
| Change (input) | `React.ChangeEvent` | `HTMLInputElement` | `value`, `checked`, `files` |
| Change (select) | `React.ChangeEvent` | `HTMLSelectElement` | `value`, `selectedIndex` |
| Submit (form) | `React.FormEvent` | `HTMLFormElement` | `elements`, `reset()`, `submit()` |
| Key press | `React.KeyboardEvent` | `HTMLElement` | `key`, `code`, `ctrlKey` |
| Focus/blur | `React.FocusEvent` | `HTMLElement` | `relatedTarget` |
| Clipboard | `React.ClipboardEvent` | `HTMLElement` | `clipboardData` |
| Drag/Drop | `React.DragEvent` | `HTMLElement` | `dataTransfer`, `clientX` |

---

## 7. Hooks Tipados

### useState

  ```typescript
// Tipo inferido
const [count, setCount] = useState(0); // number

// Tipo explícito necesario si inicia en null
const [user, setUser] = useState<User | null>(null);

// Array
const [items, setItems] = useState<string[]>([]);

// Objeto complejo
interface FormData {
  email: string;
  password: string;
}

const [formData, setFormData] = useState<FormData>({
  email: '',
  password: ''
});
```

#### Anatomía de useState con TypeScript

**1. Cómo TypeScript infiere el tipo desde el valor inicial:**

```typescript
// Caso 1: Valor primitivo simple
const [count, setCount] = useState(0);
//                    ^^^
// TypeScript ve el literal 0 e infiere:
// count: number
// setCount: (value: number) => void
// setCount: (value: (prev: number) => number) => void

// Caso 2: Objeto con inferencia exacta
const [user, setUser] = useState({ id: '1', name: 'Juan' });
//                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
// TypeScript infiere el tipo EXACTO del objeto:
// user: { id: string; name: string }
// setUser: (value: { id: string; name: string }) => void

// ¡Cuidado! El tipo es EXACTO, no permite propiedades extra:
setUser({ id: '2', name: 'Ana', email: 'ana@test.com' });
//                            ^^^^^^^^^^^^^^^^^^^^^^
// ❌ Error: 'email' no existe en el tipo inferido
```

**2. Cuándo necesitas especificar el tipo explícitamente:**

```typescript
// Caso A: Estado inicial es null
const [user, setUser] = useState<User | null>(null);
//                    ^^^^^^^^^^^^^^^
// TypeScript no puede inferir User de null
// Así que especificamos: User | null

// Caso B: Array inicial vacío
const [items, setItems] = useState<string[]>([]);
//                    ^^^^^^^^^^^^^^
// TypeScript inferiría never[] de []
// Así que especificamos: string[]

// Caso C: Union type complejo
const [status, setStatus] = useState<'idle' | 'loading' | 'success'>('idle');
//                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
// Sin el tipo explícito, status sería string
// Con el tipo explícito, solo acepta 'idle', 'loading', 'success'
```

**3. Problema: Type Widening (ensanchamiento de tipos)**

```typescript
// PROBLEMA: TypeScript ensancha literales a su tipo base
const [status, setStatus] = useState('idle');
//                    ^^^^^
// TypeScript infiere: status: string (no 'idle' | 'loading' | etc)

setStatus('loading'); // ✅
setStatus('any-value-here'); // ✅ TypeScript lo permite (es string)
setStatus(123); // ❌ Error, 123 no es string

// SOLUCIÓN 1: Tipo explícito con literal union
const [status, setStatus] = useState<'idle' | 'loading' | 'success'>('idle');
//                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
// Ahora solo acepta esos 3 valores

// SOLUCIÓN 2: as const para objetos inmutables
const initialState = { count: 0, name: 'Juan' } as const;
//                    ^^^^^^^
// as const hace el tipo readonly y con valores exactos

const [state, setState] = useState(initialState);
// state: { readonly count: 0; readonly name: 'Juan'; }

// PERO no puedes modificar:
setState({ ...state, count: 1 }); // ✅ Esto crea un nuevo objeto
state.count = 1; // ❌ Error, es readonly
```

**4. El tipo de la función setState:**

```typescript
const [count, setCount] = useState(0);

// setCount tiene DOS firmas:
// 1. Valor directo:
setCount(5); // ✅

// 2. Función que recibe el valor anterior:
setCount(prev => prev + 1); // ✅

// TypeScript sabe ambas formas:
setCount: (value: number | ((prevState: number) => number)) => void
//            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
// Puede ser el valor directamente O una función que produce el valor

// Ejemplos:
setCount(10); // ✅ Valor directo

setCount(prev => prev + 1); // ✅ Función con valor anterior
//          ^^^^ TypeScript sabe que prev es number

setCount(prev => {
  console.log('Previous:', prev); // prev: number
  return prev + 1;
});
```

**5. setState con objetos:**

```typescript
interface User {
  id: string;
  name: string;
  email: string;
  age?: number;
}

const [user, setUser] = useState<User>({ id: '1', name: 'Juan', email: 'juan@test.com' });

// Opción 1: Reemplazar todo el objeto
setUser({ id: '2', name: 'Ana', email: 'ana@test.com' }); // ✅

// Opción 2: Actualizar parcialmente (con spread)
setUser(prev => ({ ...prev, name: 'Nuevo Nombre' }));
//                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
// Preserva el resto, actualiza solo name

// Opción 3: Type-safe partial update con Partial<T>
const updateName = (name: string) => {
  setUser(prev => ({ ...prev, name }));
};

// Opción 4: Usar utility types para actualizaciones
function updateField<K extends keyof User>(key: K, value: User[K]) {
  setUser(prev => ({ ...prev, [key]: value }));
}
//                    ^^^^^^^
// Type-safe: key debe ser una propiedad de User
// value debe ser del tipo correcto para esa propiedad

updateField('name', 'Nuevo'); // ✅
updateField('age', 30); // ✅
updateField('age', '30'); // ❌ Error, age debe ser number | undefined, no string
```

**6. Patrones comunes con useState:**

```typescript
// Pattern 1: Discriminated union para estados complejos
type FetchState<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; error: Error };

function useFetch<T>(url: string) {
  const [state, setState] = useState<FetchState<T>>({ status: 'idle' });

  // Ahora TypeScript hace narrowing según status
  if (state.status === 'success') {
    console.log(state.data); // ✅ TypeScript sabe que data existe
  }
}

// Pattern 2: Estado inicial complejo
interface State {
  user: User | null;
  loading: boolean;
  error: string | null;
}

const initialState: State = {
  user: null,
  loading: false,
  error: null,
};

const [state, setState] = useState<State>(initialState);
// Mejor legibilidad y type safety

// Pattern 3: Reducer para estado complejo (más robusto)
// (ver sección de useReducer más abajo)
```

**7. Gotchas comunes:**

```typescript
// Gotcha 1: Mutación del estado
const [list, setList] = useState<number[]>([1, 2, 3]);

// ❌ MAL - Mutación directa
list.push(4);
setList(list); // ¡React no detecta el cambio!

// ✅ BIEN - Nuevo array
setList([...list, 4]);
// O:
setList(prev => [...prev, 4]);

// Gotcha 2: Referencia circular en objetos
const [nested, setNested] = useState<{ items: number[] }>({ items: [] });

// ❌ MAL - El spread puede causar problemas de profundidad
setNested({ ...nested, items: [...nested.items, 4] });

// ✅ BIEN - Función de actualización
setNested(prev => ({ ...prev, items: [...prev.items, 4] }));

// Gotcha 3: Type assertion innecesario
const [value, setValue] = useState<any>(null);
//           ^^^ Evitar any

// ✅ Mejor con tipo específico
const [value, setValue] = useState<string | null>(null);
```

### useRef

  ```typescript
// Referencia a elemento DOM
const inputRef = useRef<HTMLInputElement>(null);

useEffect(() => {
  inputRef.current?.focus();
}, []);

<input ref={inputRef} />

// Valor mutable
const countRef = useRef<number>(0);

countRef.current += 1;
```

#### Dos Usos, Dos Tipos de useRef

`useRef` tiene dos propósitos muy diferentes en React:

**1. Referencia a Elementos DOM**

```typescript
const inputRef = useRef<HTMLInputElement>(null);
//             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
// useRef<T>(initialValue)
// T es el tipo de .current

// TypeScript entiende:
// inputRef.current: HTMLInputElement | null
```

**Por qué el null inicial:**
```typescript
// En el primer render, el ref es null (el elemento no existe aún)
inputRef.current; // null

// Después del montaje, React lo asigna:
<input ref={inputRef} />
inputRef.current; // HTMLInputElement
```

**El flujo del ciclo de vida:**
```
1. Componente renderiza por primera vez
   ↓
2. inputRef.current es null (el elemento HTML no existe en DOM)
   ↓
3. React renderiza: <input ref={inputRef} />
   ↓
4. React crea el elemento HTML y lo pone en el DOM
   ↓
5. React actualiza: inputRef.current = <el elemento HTML>
   ↓
6. inputRef.current ahora es HTMLInputElement
```

**Por qué el optional chaining `?.`:**
```typescript
useEffect(() => {
  inputRef.current?.focus(); // ← ?. es importante
  //               ^^^^^^^^^
  // TypeScript: inputRef.current podría ser null
  // En runtime: Si es null, no llama a focus (no error)
}, []);

// SIN optional chaining:
useEffect(() => {
  inputRef.current.focus(); // ❌ TypeScript error: Object is possibly 'null'
}, []);
```

**2. Valores persistentes (no DOM refs)**

```typescript
const countRef = useRef<number>(0);
//             ^^^^^^^^^^^^^^^^^^^^^^^^
// Ref para almacenar un valor que persiste entre renders
// sin causar re-render cuando cambia

countRef.current += 1; // Cambia el valor, NO causa re-render
//            ^^^^^^^
// .current es mutable (aunque sea const)
```

**Diferencia clave entre los dos usos:**
```typescript
// DOM Ref
const domRef = useRef<HTMLInputElement>(null);
// - Tipo: HTMLInputElement | null
// - Propósito: Acceder al elemento DOM
// - Es null hasta que el componente monta
// - React lo asigna automáticamente

// Value Ref
const valueRef = useRef<number>(0);
// - Tipo: MutableRefObject<number>
// - Propósito: Almacenar valor persistente
// - NO es null (tiene valor desde el inicio)
// - Tú lo asignas manualmente

// Tipo exacto de cada uno:
domRef: React.RefObject<HTMLInputElement>
//          ^^^^^^^^^^^^^^^
// .current es readonly (React lo asigna)
// .current es T | null

valueRef: React.MutableRefObject<number>
//          ^^^^^^^^^^^^^^^^^^^^
// .current es mutable (tú puedes asignar)
// .current es T (no null)
```

#### Anatomía de DOM Refs

**Tipos de elementos DOM comunes:**
```typescript
useRef<HTMLDivElement>(null);   // <div>
useRef<HTMLButtonElement>(null); // <button>
useRef<HTMLInputElement>(null);  // <input>, <textarea>
useRef<HTMLSelectElement>(null); // <select>
useRef<HTMLAnchorElement>(null); // <a>
useRef<HTMLImageElement>(null);  // <img>
useRef<HTMLVideoElement>(null);  // <video>
useRef<HTMLCanvasElement>(null); // <canvas>
```

**Propiedades que TypeScript conoce:**
```typescript
const inputRef = useRef<HTMLInputElement>(null);

// Después de que React lo asigna:
inputRef.current?.focus();     // ✅ void - enfoca el input
inputRef.current?.blur();      // ✅ void - quita el foco
inputRef.current?.value;       // ✅ string - valor del input
inputRef.current?.type;        // ✅ string - tipo del input
inputRef.current?.checked;     // ✅ boolean - para checkbox/radio
inputRef.current?.disabled;    // ✅ boolean
inputRef.current?.select();    // ✅ void - selecciona todo el texto

const formRef = useRef<HTMLFormElement>(null);
formRef.current?.submit();     // ✅ void - envía el formulario
formRef.current?.reset();      // ✅ void - reinicia el formulario
formRef.current?.elements;     // ✅ HTMLCollection - campos del formulario
```

#### Patrones Comunes con Refs

**1. Focus automático:**
```typescript
function Modal() {
  const inputRef = useRef<HTMLInputElement>(null);

  useEffect(() => {
    // Después de que el modal se monta, enfocar el input
    inputRef.current?.focus();
  }, []);

  return (
    <dialog>
      <input ref={inputRef} placeholder="Enter name..." />
    </dialog>
  );
}
```

**2. Scroll a elemento:**
```typescript
function Chat() {
  const messagesEndRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    // Scroll al final cuando hay nuevos mensajes
    messagesEndRef.current?.scrollIntoView({ behavior: 'smooth' });
  }, [messages]);

  return (
    <div>
      {messages.map(msg => <Message key={msg.id} text={msg.text} />)}
      <div ref={messagesEndRef} />
      {/* ^^^ Este elemento invisible marca el final */}
    </div>
  );
}
```

**3. Medir dimensiones de elemento:**
```typescript
function ResizableBox() {
  const boxRef = useRef<HTMLDivElement>(null);
  const [dimensions, setDimensions] = useState({ width: 0, height: 0 });

  useEffect(() => {
    const updateDimensions = () => {
      if (boxRef.current) {
        setDimensions({
          width: boxRef.current.offsetWidth,
          height: boxRef.current.offsetHeight
        });
      }
    };

    updateDimensions();
    window.addEventListener('resize', updateDimensions);
    return () => window.removeEventListener('resize', updateDimensions);
  }, []);

  return (
    <div ref={boxRef}>
      Size: {dimensions.width} x {dimensions.height}
    </div>
  );
}
```

**4. Animaciones y Canvas:**
```typescript
function CanvasGame() {
  const canvasRef = useRef<HTMLCanvasElement>(null);

  useEffect(() => {
    const canvas = canvasRef.current;
    if (!canvas) return;

    const ctx = canvas.getContext('2d');
    if (!ctx) return;

    // TypeScript sabe que ctx es CanvasRenderingContext2D
    ctx.fillStyle = 'red';
    ctx.fillRect(10, 10, 100, 100);
  }, []);

  return <canvas ref={canvasRef} width={800} height={600} />;
}
```

#### Anatomía de Value Refs

**1. Contador sin re-render:**
```typescript
function Counter() {
  const [count, setCount] = useState(0);
  const renderCount = useRef(0); // ← Persiste entre renders
  //                   ^^^^^^^^^
  // Almacenar valor que NO causa re-render al cambiar

  useEffect(() => {
    renderCount.current += 1; // Actualiza sin re-render
    console.log(`Rendered ${renderCount.current} times`);
  });

  return (
    <button onClick={() => setCount(c => c + 1)}>
      Count: {count} (rendered {renderCount.current} times)
    </button>
  );
}
```

**2. Interval y Timeout IDs:**
```typescript
function Timer() {
  const [seconds, setSeconds] = useState(0);
  const intervalIdRef = useRef<NodeJS.Timeout | null>(null);

  useEffect(() => {
    intervalIdRef.current = setInterval(() => {
      setSeconds(s => s + 1);
    }, 1000);

    return () => {
      // Cleanup: limpiar el intervalo
      if (intervalIdRef.current) {
        clearInterval(intervalIdRef.current);
      }
    };
  }, []);

  return <div>Seconds: {seconds}</div>;
}
```

**3. Previous value (valores previos):**
```typescript
function usePrevious<T>(value: T): T | undefined {
  const prevRef = useRef<T>();

  useEffect(() => {
    prevRef.current = value;
  }, [value]);

  return prevRef.current; // Retorna el valor anterior
}

function Component({ userId }: { userId: string }) {
  const prevUserId = usePrevious(userId);

  useEffect(() => {
    if (prevUserId !== userId) {
      console.log(`User changed from ${prevUserId} to ${userId}`);
      fetchUserData(userId);
    }
  }, [userId, prevUserId]);
}
```

**4. AbortController para fetch:**
```typescript
function UserProfile({ userId }: { userId: string }) {
  const [data, setData] = useState<User | null>(null);
  const abortControllerRef = useRef<AbortController | null>(null);

  useEffect(() => {
    // Crear nuevo AbortController para este efecto
    abortControllerRef.current = new AbortController();

    fetch(`/api/users/${userId}`, {
      signal: abortControllerRef.current.signal
    })
      .then(res => res.json())
      .then(setData)
      .catch(err => {
        if (err.name !== 'AbortError') {
          console.error(err);
        }
      });

    return () => {
      // Cleanup: abortar fetch si el componente se desmonta
      abortControllerRef.current?.abort();
    };
  }, [userId]);

  return data ? <div>{data.name}</div> : <div>Loading...</div>;
}
```

#### Refs vs State - ¿Cuándo usar cada uno?

```typescript
// ✅ Usa STATE cuando:
// - El valor debe causar re-render al cambiar
// - El valor se muestra en el UI
const [count, setCount] = useState(0);
// count: 0 → UI muestra "Count: 0"
// setCount(1) → Re-render → UI muestra "Count: 1"

// ✅ Usa REF cuando:
// - El valor NO debe causar re-render al cambiar
// - Necesitas persistir un valor entre renders
// - Necesitas acceder a un elemento DOM
const countRef = useRef(0);
// countRef.current: 0 → UI NO cambia
// countRef.current = 1 → NO causa re-render
```

**Tabla comparativa:**

| Característica | useState | useRef |
|---|---|---|
| Causa re-render? | ✅ Sí | ❌ No |
| Se muestra en UI? | ✅ Sí | ❌ No |
| Acceso DOM | ❌ No | ✅ Sí (con tipos HTML*) |
| Persistencia entre renders | ✅ Sí | ✅ Sí |
| Inicialización | `useState(initial)` | `useRef(initial)` |
| Actualización | `setState(newValue)` | `ref.current = newValue` |
| Tipo | `MutableRefObject<T>` | `RefObject<T \| null>` (DOM) o `MutableRefObject<T>` (value) |

### useContext

  ```typescript
interface AuthContextType {
  user: User | null;
  login: (email: string, password: string) => Promise<void>;
  logout: () => void;
}

const AuthContext = createContext<AuthContextType | undefined>(undefined);

function useAuth() {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error('useAuth debe usarse dentro de AuthProvider');
  }
  return context;
}

// Provider
function AuthProvider({ children }: { children: React.ReactNode }) {
  const [user, setUser] = useState<User | null>(null);

  const login = async (email: string, password: string) => {
    // lógica de login
  };

  const logout = () => {
    setUser(null);
  };

  return (
    <AuthContext.Provider value={{ user, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
}
```

#### El Patrón de undefined en Context

**¿Por qué `createContext<Type | undefined>(undefined)`?**

```typescript
// ❌ PROBLEMA: Default value incorrecto
const AuthContext = createContext<AuthContextType>({
  user: null,
  login: async () => {},
  logout: () => {},
});
//          ^^^^^^^^^^^^^^^^^^
// Este default value es ENGañOSO:
// - Sugiere que el contexto SIEMPRE tiene estos valores
// - Pero en realidad, si no estás dentro de un Provider, debería ser error

// ✅ SOLUCIÓN: undefined como default value
const AuthContext = createContext<AuthContextType | undefined>(undefined);
//                                    ^^^^^^^^^^
// Default value es undefined, indicando:
// "Si no hay Provider, el valor es undefined (y esto es un error)"
```

**El hook personalizado que valida:**

```typescript
function useAuth() {
  const context = useContext(AuthContext);
  //          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  // context puede ser AuthContextType | undefined

  if (!context) {
    throw new Error('useAuth debe usarse dentro de AuthProvider');
    //             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    // Lanza error si context es undefined (no hay Provider)
  }

  return context;
  // TypeScript aquí sabe que context es AuthContextType (no undefined)
}
```

**Type narrowing que TypeScript aplica:**
```typescript
function useAuth() {
  const context = useContext(AuthContext);
  // context: AuthContextType | undefined

  if (!context) {
    // Aquí context es undefined
    throw new Error('...');
  }

  // Después del if (!context), TypeScript sabe que context NO es undefined
  // Type narrowing: AuthContextType | undefined → AuthContextType
  return context;
  //       ^^^^^^^
  // TypeScript sabe que context tiene user, login, logout
}
```

#### Flujo de Tipos del Context al Consumer

**1. Creación del Context:**
```typescript
interface AuthContextType {
  user: User | null;
  login: (email: string, password: string) => Promise<void>;
  logout: () => void;
}

const AuthContext = createContext<AuthContextType | undefined>(undefined);
//                                    ^^^^^^^^^^^^^^^^
// Tipo que el contexto puede contener
```

**2. El Provider define el valor:**
```typescript
function AuthProvider({ children }: { children: React.ReactNode }) {
  const [user, setUser] = useState<User | null>(null);

  const login = async (email: string, password: string) => {
    // Lógica de login...
    const response = await fetch('/api/login', {
      method: 'POST',
      body: JSON.stringify({ email, password })
    });
    const userData = await response.json();
    setUser(userData);
  };

  const logout = () => {
    setUser(null);
  };

  return (
    <AuthContext.Provider value={{ user, login, logout }}>
      {/*                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
          TypeScript valida que esto cumpla con AuthContextType
          user: User | null ✅
          login: (email, password) => Promise<void> ✅
          logout: () => void ✅
      */}
      {children}
    </AuthContext.Provider>
  );
}
```

**3. El Consumer usa el hook tipado:**
```typescript
function UserProfile() {
  const { user, login, logout } = useAuth();
  //    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  // useAuth retorna AuthContextType (gracias al type narrowing)

  return (
    <div>
      {user ? (
        <>
          <p>Welcome, {user.name}</p>
          <button onClick={logout}>Logout</button>
        </>
      ) : (
        <LoginForm onLogin={login} />
      )}
    </div>
  );
}

// TypeScript sabe:
// user: User | null (puede ser null si no está logueado)
// login: (email: string, password: string) => Promise<void>
// logout: () => void
```

#### Alternativa: Default Value en lugar de undefined

```typescript
// En lugar de undefined, puedes usar un valor por defecto real

interface AuthContextType {
  user: User | null;
  login: (email: string, password: string) => Promise<void>;
  logout: () => void;
}

const defaultContext: AuthContextType = {
  user: null,
  login: async () => { throw new Error('Not implemented'); },
  logout: () => { throw new Error('Not implemented'); },
};

const AuthContext = createContext<AuthContextType>(defaultContext);
//                                    ^^^^^^^^^^^^^^^
// Ahora el contexto TIENE SIEMPRE un valor

function useAuth() {
  return useContext(AuthContext);
  // No necesitas validar porque siempre hay valor
}

// Desventaja: Los errores son menos obvios
// Si usas useAuth fuera de AuthProvider:
const { login } = useAuth();
await login('test@test.com', 'pass');
// Error: "Not implemented" (no es tan claro como "useAuth must be used within AuthProvider")
```

#### Context con Genéricos

```typescript
// Context genérico para cualquier tipo de datos

function createGenericContext<T>() {
  const GenericContext = createContext<T | undefined>(undefined);

  const useGenericContext = () => {
    const context = useContext(GenericContext);
    if (!context) {
      throw new Error('useGenericContext must be used within GenericProvider');
    }
    return context;
  };

  return [GenericContext, useGenericContext] as const;
}

// Uso para crear contextos específicos:
const [UserContext, useUser] = createGenericContext<User>();
const [ThemeContext, useTheme] = createGenericContext<Theme>();

// Ahora tienes contextos tipados automáticamente
```

#### Patrones Comunes con Context

**1. Context con funciones memoizadas:**

```typescript
function AuthProvider({ children }: { children: React.ReactNode }) {
  const [user, setUser] = useState<User | null>(null);

  const login = useCallback(async (email: string, password: string) => {
    const response = await fetch('/api/login', { method: 'POST', body: JSON.stringify({ email, password }) });
    const userData = await response.json();
    setUser(userData);
  }, []);

  const logout = useCallback(() => {
    setUser(null);
  }, []);

  // memoizar el value del contexto para evitar re-renders innecesarios
  const value = useMemo(
    () => ({ user, login, logout }),
    [user, login, logout]
  );

  return (
    <AuthContext.Provider value={value}>
      {children}
    </AuthContext.Provider>
  );
}
```

**2. Context con reducer (tipo useReducer + context):**

```typescript
interface State {
  theme: 'light' | 'dark';
  language: string;
}

type Action =
  | { type: 'SET_THEME'; payload: 'light' | 'dark' }
  | { type: 'SET_LANGUAGE'; payload: string };

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case 'SET_THEME':
      return { ...state, theme: action.payload };
    case 'SET_LANGUAGE':
      return { ...state, language: action.payload };
    default:
      return state;
  }
}

interface AppContextType {
  state: State;
  dispatch: React.Dispatch<Action>;
}

const AppContext = createContext<AppContextType | undefined>(undefined);

function AppProvider({ children }: { children: React.ReactNode }) {
  const [state, dispatch] = useReducer(reducer, {
    theme: 'light',
    language: 'en'
  });

  const value = useMemo(() => ({ state, dispatch }), [state]);

  return <AppContext.Provider value={value}>{children}</AppContext.Provider>;
}

function useApp() {
  const context = useContext(AppContext);
  if (!context) throw new Error('useApp must be used within AppProvider');
  return context;
}

// Uso:
function ThemeToggle() {
  const { state, dispatch } = useApp();
  return (
    <button onClick={() => dispatch({ type: 'SET_THEME', payload: state.theme === 'light' ? 'dark' : 'light' })}>
      {state.theme}
    </button>
  );
}
```

**3. Context con múltiples contextos (context splitting):**

```typescript
// En lugar de un contexto gigante, separa por dominio

const AuthContext = createContext<AuthContextType | undefined>(undefined);
const ThemeContext = createContext<ThemeContextType | undefined>(undefined);

function AppProviders({ children }: { children: React.ReactNode }) {
  return (
    <AuthProvider>
      <ThemeProvider>
        {children}
      </ThemeProvider>
    </AuthProvider>
  );
}

// Los componentes solo se suscriben al contexto que necesitan
function UserProfile() {
  const { user } = useAuth(); // Solo se actualiza si user cambia
  return <div>{user?.name}</div>;
}

function ThemeButton() {
  const { theme, toggleTheme } = useTheme(); // Solo se actualiza si theme cambia
  return <button onClick={toggleTheme}>{theme}</button>;
}
```

### useReducer

  ```typescript
// Estado
interface State {
  count: number;
  error: string | null;
}

// Acciones
type Action =
  | { type: 'increment' }
  | { type: 'decrement' }
  | { type: 'reset' }
  | { type: 'error'; payload: string };

// Reducer
function reducer(state: State, action: Action): State {
  switch (action.type) {
    case 'increment':
      return { ...state, count: state.count + 1 };
    case 'decrement':
      return { ...state, count: state.count - 1 };
    case 'reset':
      return { count: 0, error: null };
    case 'error':
      return { ...state, error: action.payload };
    default:
      return state;
  }
}

// Uso
function Counter() {
  const [state, dispatch] = useReducer(reducer, { count: 0, error: null });

  return (
    <div>
      <p>Count: {state.count}</p>
      <button onClick={() => dispatch({ type: 'increment' })}>+</button>
      <button onClick={() => dispatch({ type: 'decrement' })}>-</button>
    </div>
  );
}
```

---

## 18. Patrones Comunes en React + TypeScript

### Higher-Order Components (HOC) Tipados

Los HOCs son componentes que envuelven a otros componentes para agregar funcionalidad.

```typescript
// HOC que agrega funcionalidad de logging
function withLogger<P extends object>(
  Component: React.ComponentType<P>,
  componentName: string
) {
  //                        ^^^^^^^^^^^^^^^^
  // React.ComponentType es un tipo que incluye tanto componentes funcionales como de clase

  const WrappedComponent = (props: P) => {
    useEffect(() => {
      console.log(`${componentName} mounted`);
      return () => console.log(`${componentName} unmounted`);
    }, []);

    return <Component {...props} />;
  };

  WrappedComponent.displayName = `withLogger(${componentName})`;
  return WrappedComponent;
}

// Componente base
interface ButtonProps {
  label: string;
  onClick: () => void;
}

function Button({ label, onClick }: ButtonProps) {
  return <button onClick={onClick}>{label}</button>;
}

// Aplicar HOC
const LoggedButton = withLogger(Button, 'Button');
// Ahora LoggedButton tiene las mismas props que Button

// Uso:
<LoggedButton label="Click me" onClick={() => {}} />
// TypeScript sabe que LoggedButton tiene label y onClick
```

**HOC con props adicionales:**
```typescript
interface WithAuthProps {
  isAuthenticated: boolean;
}

function withAuth<P extends object>(
  Component: React.ComponentType<P & WithAuthProps>
) {
  return (props: Omit<P, keyof WithAuthProps>) => {
    //            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    // El componente envuelto NO necesita pasar isAuthenticated

    const isAuthenticated = useAuth();

    if (!isAuthenticated) {
      return <div>Please log in</div>;
    }

    return <Component {...props} isAuthenticated={isAuthenticated} />;
  };
}

// Uso:
interface DashboardProps {
  data: string;
  isAuthenticated: boolean; // Esta prop la agregará el HOC
}

function Dashboard({ data, isAuthenticated }: DashboardProps) {
  return <div>Data: {data}, Auth: {isAuthenticated}</div>;
}

const AuthDashboard = withAuth(Dashboard);

// Al usar AuthDashboard, solo necesitamos data (isAuthenticated lo pasa el HOC)
<AuthDashboard data="sample data" />
```

### Render Props con Genéricos

Render Props es un patrón donde un componente recibe una función como children/prop y retorna UI.

```typescript
interface DataSourceProps<T> {
  fetchData: () => Promise<T>;
  children: (data: T | null, loading: boolean, error: string | null) => React.ReactNode;
  //          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  //          children es una función que recibe el estado y retorna UI
}

function DataSource<T>({ fetchData, children }: DataSourceProps<T>) {
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    fetchData()
      .then(setData)
      .catch(err => setError(err.message))
      .finally(() => setLoading(false));
  }, [fetchData]);

  return <>{children(data, loading, error)}</>;
}

// Uso 1: User data
<DataSource<User> fetchData={() => fetchUser('123')}>
  {(user, loading, error) => {
    // user: User | null, loading: boolean, error: string | null
    if (loading) return <div>Loading...</div>;
    if (error) return <div>Error: {error}</div>;
    if (!user) return null;
    return <div>{user.name}</div>;
  }}
</DataSource>

// Uso 2: Product list
<DataSource<Product[]> fetchData={() => fetchProducts()}>
  {(products, loading, error) => {
    // products: Product[] | null
    if (loading) return <Spinner />;
    if (error) return <ErrorMessage error={error} />;
    if (!products) return null;
    return <ProductList products={products} />;
  }}
</DataSource>
```

**Ventajas vs Hooks:**
```typescript
// Render Props (flexible para composición)
<DataSource fetchData={fetchUser}>
  {(user) => <UserProfile user={user} />}
</DataSource>

// Hooks (más moderno y simple)
function UserProfileContainer() {
  const { data: user, loading, error } = useAsync(() => fetchUser());
  // ... mismo código
}

// Render Props aún útil cuando:
// - Necesitas pasar el data a children anidados
// - Quieres exponer más control al usuario
// - Tienes múltiples fuentes de datos relacionadas
```

### Forward Ref Tipado

Forwarding refs permite pasar refs de componentes padres a componentes hijos.

```typescript
import { forwardRef, ForwardRefRenderFunction } from 'react';

// El componente que acepta una ref
interface FancyInputProps {
  label?: string;
  error?: string;
  // ... otras props
}

const FancyInputBase: ForwardRefRenderFunction<HTMLInputElement, FancyInputProps> =
  ({ label, error, ...props }, ref) => {
    //                              ^^^
    // ref es el segundo parámetro en ForwardRefRenderFunction

    return (
      <div>
        {label && <label>{label}</label>}
        <input
          ref={ref} // Pasamos la ref al input nativo
          className={error ? 'error' : ''}
          {...props}
        />
        {error && <span className="error-message">{error}</span>}
      </div>
    );
  };

const FancyInput = forwardRef(FancyInputBase);
//                  ^^^^^^^^^^^
// forwardRef envuelve el componente para que pueda recibir refs

// Añadir displayName para mejor debugging
FancyInput.displayName = 'FancyInput';

// Uso:
function Form() {
  const inputRef = useRef<HTMLInputElement>(null);

  const focusInput = () => {
    inputRef.current?.focus();
    // ✅ ref funciona porque forwardRef la pasó al <input>
  };

  return (
    <>
      <FancyInput
        ref={inputRef}
        label="Name"
        error="Name is required"
      />
      <button onClick={focusInput}>Focus</button>
    </>
  );
}
```

**Forward Ref con genéricos:**
```typescript
interface GenericForwardRefProps<T extends React.ElementType> {
  as?: T;
  children: React.ReactNode;
}

// Esto es más complejo y requiere React.ElementRef
const GenericComponent = forwardRef<
  HTMLButtonElement | HTMLAnchorElement,
  GenericForwardRefProps<'button' | 'a'>
>(({ as: Component = 'button', children, ...props }, ref) => {
  return (
    <Component ref={ref as any} {...props}>
      {children}
    </Component>
  );
});
```

### Compound Components con Context

Compound Components son un conjunto de componentes que trabajan juntos para crear una UI completa.

```typescript
// Ejemplo: Tabs component

interface TabsContextValue {
  activeTab: string;
  setActiveTab: (tab: string) => void;
}

const TabsContext = createContext<TabsContextValue | undefined>(undefined);

function useTabsContext() {
  const context = useContext(TabsContext);
  if (!context) throw new Error('Tabs components must be used within Tabs');
  return context;
}

// Componente padre
function Tabs({ children, defaultValue }: { children: React.ReactNode; defaultValue: string }) {
  const [activeTab, setActiveTab] = useState(defaultValue);

  const value = useMemo(() => ({ activeTab, setActiveTab }), [activeTab]);

  return <TabsContext.Provider value={value}>{children}</TabsContext.Provider>;
}

// Componente hijo: Tabs.List
Tabs.List = function TabsList({ children }: { children: React.ReactNode }) {
  return <div className="tabs-list">{children}</div>;
};

// Componente hijo: Tabs.Tab
interface TabProps {
  value: string;
  children: React.ReactNode;
}

Tabs.Tab = function Tab({ value, children }: TabProps) {
  const { activeTab, setActiveTab } = useTabsContext();

  const isActive = activeTab === value;

  return (
    <button
      className={`tab ${isActive ? 'active' : ''}`}
      onClick={() => setActiveTab(value)}
    >
      {children}
    </button>
  );
};

// Componente hijo: Tabs.Panel
Tabs.Panel = function TabPanel({ value, children }: TabProps) {
  const { activeTab } = useTabsContext();

  if (activeTab !== value) return null;

  return <div className="tab-panel">{children}</div>;
};

// Uso:
function MyTabs() {
  return (
    <Tabs defaultValue="tab1">
      <Tabs.List>
        <Tabs.Tab value="tab1">Tab 1</Tabs.Tab>
        <Tabs.Tab value="tab2">Tab 2</Tabs.Tab>
        <Tabs.Tab value="tab3">Tab 3</Tabs.Tab>
      </Tabs.List>

      <Tabs.Panel value="tab1">
        Content for Tab 1
      </Tabs.Panel>

      <Tabs.Panel value="tab2">
        Content for Tab 2
      </Tabs.Panel>

      <Tabs.Panel value="tab3">
        Content for Tab 3
      </Tabs.Panel>
    </Tabs>
  );
}
```

**Ventajas de Compound Components:**
- **Colocación flexible**: El usuario decide dónde va cada componente
- **Declarativo**: El JSX refleja la estructura visual
- **Estado compartido**: El contexto maneja el estado automáticamente

### Custom Hooks Genéricos

Los custom hooks pueden usar genéricos para trabajar con diferentes tipos de datos.

```typescript
// Hook de fetch genérico
function useFetch<T>(url: string, options?: RequestInit) {
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const controller = new AbortController();

    fetch(url, { ...options, signal: controller.signal })
      .then(res => res.json() as Promise<T>)
      .then(setData)
      .catch(err => {
        if (err.name !== 'AbortError') {
          setError(err.message);
        }
      })
      .finally(() => setLoading(false));

    return () => controller.abort();
  }, [url, JSON.stringify(options)]);

  return { data, loading, error };
}

// Uso con diferentes tipos:
interface User {
  id: string;
  name: string;
}

interface Product {
  sku: string;
  title: string;
  price: number;
}

// Para usuarios:
const { data: user, loading: userLoading } = useFetch<User>('/api/user/1');
// data: User | null

// Para productos:
const { data: products, loading: productsLoading } = useFetch<Product[]>('/api/products');
// data: Product[] | null
```

**Hook con genéricos y callbacks:**
```typescript
function useForm<T extends Record<string, any>>(initialValues: T) {
  const [values, setValues] = useState<T>(initialValues);
  const [errors, setErrors] = useState<Partial<Record<keyof T, string>>>({});

  const setValue = <K extends keyof T>(field: K, value: T[K]) => {
    setValues(prev => ({ ...prev, [field]: value }));
    // Clear error when user starts typing
    setErrors(prev => ({ ...prev, [field]: undefined }));
  };

  const validate = (rules: { [K in keyof T]?: (value: T[K]) => string | undefined }) => {
    const newErrors: Partial<Record<keyof T, string>> = {};
    let isValid = true;

    for (const [field, rule] of Object.entries(rules)) {
      const error = rule(values[field as keyof T]);
      if (error) {
        newErrors[field as keyof T] = error;
        isValid = false;
      }
    }

    setErrors(newErrors);
    return isValid;
  };

  return { values, errors, setValue, validate };
}

// Uso:
interface LoginForm {
  email: string;
  password: string;
}

function Login() {
  const { values, errors, setValue, validate } = useForm<LoginForm>({
    email: '',
    password: ''
  });

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();

    const isValid = validate({
      email: (v) => (!v.includes('@') ? 'Invalid email' : undefined),
      password: (v) => (v.length < 8 ? 'Password too short' : undefined)
    });

    if (isValid) {
      console.log('Submit:', values);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        value={values.email}
        onChange={(e) => setValue('email', e.target.value)}
      />
      {errors.email && <span className="error">{errors.email}</span>}

      <input
        type="password"
        value={values.password}
        onChange={(e) => setValue('password', e.target.value)}
      />
      {errors.password && <span className="error">{errors.password}</span>}

      <button type="submit">Login</button>
    </form>
  );
}
```

**Hook con restricciones de tipo:**
```typescript
// Hook que trabaja con cualquier cosa que tenga una propiedad 'id'
function useList<T extends { id: string }>(initialItems: T[]) {
  const [items, setItems] = useState<T[]>(initialItems);

  const add = (item: T) => setItems(prev => [...prev, item]);
  const remove = (id: string) => setItems(prev => prev.filter(item => item.id !== id));
  const update = (id: string, updates: Partial<T>) =>
    setItems(prev => prev.map(item => (item.id === id ? { ...item, ...updates } : item)));

  const findById = (id: string): T | undefined => items.find(item => item.id === id);

  return { items, add, remove, update, findById };
}

// Uso:
interface Todo {
  id: string;
  text: string;
  completed: boolean;
}

function TodoApp() {
  const { items: todos, add, remove, update } = useList<Todo>([]);

  const addTodo = () => {
    add({ id: Date.now().toString(), text: 'New todo', completed: false });
  };

  // TypeScript sabe que update acepta Partial<Todo>
  update('123', { completed: true }); // ✅
  update('123', { text: 'Updated' }); // ✅
  update('123', { invalidProp: true }); // ❌ Error
}
```

---

## 8. NestJS: DTOs y Validación

Los DTOs son cruciales en backend para validar datos de entrada.

### DTO básico

  ```typescript
import { IsEmail, IsString, MinLength, IsOptional } from 'class-validator';

export class CreateUserDto {
  @IsString()
  @MinLength(2)
  name: string;

  @IsEmail()
  email: string;

  @IsString()
  @MinLength(8)
  password: string;

  @IsOptional()
  @IsString()
  avatar?: string;
}

// En el controlador
@Post()
async create(@Body() createUserDto: CreateUserDto) {
  return this.userService.create(createUserDto);
}
```

### DTO de actualización

  ```typescript
import { PartialType } from '@nestjs/mapped-types';

// Automáticamente hace todas las propiedades opcionales
export class UpdateUserDto extends PartialType(CreateUserDto) {}

// Ahora puedes actualizar solo lo que necesites
@Patch(':id')
async update(
  @Param('id') id: string,
  @Body() updateUserDto: UpdateUserDto
) {
  return this.userService.update(id, updateUserDto);
}
```

### Tipos de respuesta

  ```typescript
// Entidad (lo que devuelve la DB)
export class User {
  id: string;
  name: string;
  email: string;
  password: string; // No queremos exponerlo
  createdAt: Date;
}

// DTO de respuesta (lo que enviamos al cliente)
export class UserResponseDto {
  id: string;
  name: string;
  email: string;
  createdAt: Date;
}

// Transformación
@Get(':id')
async findOne(@Param('id') id: string): Promise<UserResponseDto> {
  const user = await this.userService.findOne(id);
  
  // Excluimos el password
  const { password, ...userResponse } = user;
  return userResponse;
}
```

---

## 9. NestJS: Servicios y Repositorios

### Service típico

  ```typescript
import { Injectable, NotFoundException } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';

@Injectable()
export class UserService {
  constructor(
    @InjectRepository(User)
    private readonly userRepository: Repository<User>,
  ) {}

  async findAll(): Promise<User[]> {
    return this.userRepository.find();
  }

  async findOne(id: string): Promise<User> {
    const user = await this.userRepository.findOne({ where: { id } });
    
    if (!user) {
      throw new NotFoundException(`User with ID ${ id } not found`);
    }
    
    return user;
  }

  async create(createUserDto: CreateUserDto): Promise<User> {
    const user = this.userRepository.create(createUserDto);
    return this.userRepository.save(user);
  }

  async update(id: string, updateUserDto: UpdateUserDto): Promise<User> {
    const user = await this.findOne(id); // Verifica que existe
    Object.assign(user, updateUserDto);
    return this.userRepository.save(user);
  }

  async remove(id: string): Promise<void> {
    const result = await this.userRepository.delete(id);
    
    if (result.affected === 0) {
      throw new NotFoundException(`User with ID ${ id } not found`);
    }
  }
}
```

---

## 10. Type Guards y Narrowing

TypeScript necesita ayuda para entender qué tipo es una variable en diferentes contextos.

### Type Guards personalizados

  ```typescript
// Verificar si es un tipo específico
function isUser(obj: any): obj is User {
  return obj && typeof obj.id === 'string' && typeof obj.email === 'string';
}

function processData(data: unknown) {
  if (isUser(data)) {
    // TypeScript ahora sabe que data es User
    console.log(data.email);
  }
}

// Con genéricos
function isArrayOf<T>(
  arr: any,
  check: (item: any) => item is T
): arr is T[] {
  return Array.isArray(arr) && arr.every(check);
}

// Uso
if (isArrayOf(data, isUser)) {
  // data es User[]
  data.forEach(user => console.log(user.email));
}
```

### Narrowing con typeof e instanceof

  ```typescript
function processValue(value: string | number) {
  if (typeof value === 'string') {
    // TypeScript sabe que es string
    return value.toUpperCase();
  } else {
    // TypeScript sabe que es number
    return value.toFixed(2);
  }
}

class ApiError extends Error {
  constructor(public statusCode: number, message: string) {
    super(message);
  }
}

function handleError(error: unknown) {
  if (error instanceof ApiError) {
    console.log(`API Error ${ error.statusCode }: ${ error.message } `);
  } else if (error instanceof Error) {
    console.log(`Error: ${ error.message } `);
  } else {
    console.log('Unknown error');
  }
}
```

---

## 11. Operadores Útiles

### Optional Chaining(?.)

  ```typescript
// Sin optional chaining
const userName = user && user.profile && user.profile.name;

// Con optional chaining
const userName = user?.profile?.name;

// Con arrays
const firstFriend = user?.friends?.[0];

// Con funciones
user?.fetchData?.();
```

### Nullish Coalescing(??)

  ```typescript
// ?? solo verifica null o undefined, NO "", 0, false
const name = user.name ?? 'Guest'; // Si name es "", usa ""
const age = user.age ?? 18; // Si age es 0, usa 0

// Diferencia con ||
const nameOr = user.name || 'Guest'; // Si name es "", usa 'Guest'
const ageOr = user.age || 18; // Si age es 0, usa 18
```

### Non - null Assertion(!)

  ```typescript
// Le dices a TypeScript "sé que esto NO es null"
const input = document.getElementById('email')!; // Afirmas que existe
input.value = 'test@example.com';

// CUIDADO: Si está null, rompe en runtime
// Mejor usar optional chaining:
document.getElementById('email')?.value;
```

---

## 12. Casos Reales Combinados

### Hook de API completo

  ```typescript
interface ApiState<T> {
  data: T | null;
  loading: boolean;
  error: string | null;
}

type ApiAction<T> = 
  | { type: 'FETCH_START' }
  | { type: 'FETCH_SUCCESS'; payload: T }
  | { type: 'FETCH_ERROR'; payload: string };

function apiReducer<T>(state: ApiState<T>, action: ApiAction<T>): ApiState<T> {
  switch (action.type) {
    case 'FETCH_START':
      return { ...state, loading: true, error: null };
    case 'FETCH_SUCCESS':
      return { data: action.payload, loading: false, error: null };
    case 'FETCH_ERROR':
      return { ...state, loading: false, error: action.payload };
    default:
      return state;
  }
}

function useApi<T>(url: string) {
  const [state, dispatch] = useReducer<React.Reducer<ApiState<T>, ApiAction<T>>>(
    apiReducer,
    { data: null, loading: false, error: null }
  );

  const fetchData = useCallback(async () => {
    dispatch({ type: 'FETCH_START' });
    
    try {
      const response = await fetch(url);
      if (!response.ok) throw new Error('Network error');
      const data = await response.json();
      dispatch({ type: 'FETCH_SUCCESS', payload: data });
    } catch (error) {
      dispatch({ 
        type: 'FETCH_ERROR', 
        payload: error instanceof Error ? error.message : 'Unknown error'
      });
    }
  }, [url]);

  useEffect(() => {
    fetchData();
  }, [fetchData]);

  return { ...state, refetch: fetchData };
}
```

### Servicio con caché

  ```typescript
@Injectable()
export class CachedUserService {
  private cache = new Map<string, { data: User; timestamp: number }>();
  private readonly CACHE_TTL = 5 * 60 * 1000; // 5 minutos

  constructor(
    @InjectRepository(User)
    private readonly userRepository: Repository<User>,
  ) {}

  async findOne(id: string): Promise<User> {
    // Verificar caché
    const cached = this.cache.get(id);
    if (cached && Date.now() - cached.timestamp < this.CACHE_TTL) {
      return cached.data;
    }

    // Buscar en DB
    const user = await this.userRepository.findOne({ where: { id } });
    if (!user) {
      throw new NotFoundException(`User ${ id } not found`);
    }

    // Guardar en caché
    this.cache.set(id, { data: user, timestamp: Date.now() });
    return user;
  }

  invalidateCache(id: string): void {
    this.cache.delete(id);
  }
}
```

---

## 13. Tipos Avanzados

Una vez dominados los básicos, estos tipos te permiten crear abstracciones más poderosas.

### Conditional Types

Permiten elegir un tipo basado en una condición.

```typescript
// Tipo condicional básico
type IsString<T> = T extends string ? 'yes' : 'no';

type A = IsString<string>; // 'yes'
type B = IsString<number>; // 'no'

// Inferencia en conditional types
type ReturnType<T> = T extends (...args: any[]) => infer R ? R : never;

type FuncReturn = ReturnType<() => number>; // number

// Uso práctico: API responses
type ApiResponse<T> = T extends Promise<infer U> ? U : T;

// Ejemplo con arrays
type Flatten<T> = T extends (infer U)[] ? U : T;

type ElementType = Flatten<number[]>; // number
```

### Mapped Types

Transforman propiedades de un tipo existente.

```typescript
// Hacer todas las propiedades opcionales (similar a Partial)
type Optional<T> = {
  [K in keyof T]?: T[K];
};

// Hacer todas las propiedades readonly
type Readonly<T> = {
  readonly [K in keyof T]: T[K];
};

// Transformar tipos de propiedades
type Stringify<T> = {
  [K in keyof T]: string;
};

interface User {
  id: number;
  name: string;
  active: boolean;
}

type UserStrings = Stringify<User>; // { id: string; name: string; active: string; }

// Remover propiedades específicas
type Without<T, K extends keyof T> = {
  [P in Exclude<keyof T, K>]: T[P];
};

type UserWithoutId = Without<User, 'id'>;
```

### Template Literal Types

Permiten crear tipos basados en strings.

```typescript
// Eventos de mouse
type MouseEventType = 'click' | 'dblclick' | 'mouseup' | 'mousedown';

type MouseEventHandler = `on${Capitalize<MouseEventType>}`;

type Handler = 'onClick' | 'onDblclick' | 'onMouseup' | 'onMousedown';

// Rutas de API
type HttpMethod = 'GET' | 'POST' | 'PUT' | 'DELETE';

type ApiRoute = `${HttpMethod} /api/${string}`;

const route: ApiRoute = 'GET /api/users'; // ✅
const invalid: ApiRoute = 'PATCH /api/users'; // ❌ no es método válido
```

### Utility Types Avanzados

```typescript
// Extract: Extrae tipos que cumplen una condición
type T1 = Extract<'a' | 'b' | 'c', 'a' | 'f'>; // 'a'

// Exclude: Excluye tipos que cumplen una condición
type T2 = Exclude<'a' | 'b' | 'c', 'a' | 'f'>; // 'b' | 'c'

// NonNullable: Remueve null y undefined
type T3 = NonNullable<string | number | undefined>; // string | number

// Parameters: Extrae tipos de parámetros de función
type T4 = Parameters<(a: string, b: number) => void>; // [string, number]

// ConstructorParameters: Para constructores
type T5 = ConstructorParameters<ErrorConstructor>; // [message?: string]
```

---

## 14. Configuración de TypeScript (tsconfig.json)

El archivo `tsconfig.json` controla cómo TypeScript compila tu código.

### Configuración básica

```json
{
  "compilerOptions": {
    "target": "ES2020",              // Versión de JavaScript objetivo
    "module": "commonjs",            // Sistema de módulos
    "lib": ["ES2020", "DOM"],        // Librerías disponibles
    "outDir": "./dist",              // Directorio de salida
    "rootDir": "./src",              // Directorio raíz de fuentes
    "strict": true,                  // Modo estricto (recomendado)
    "esModuleInterop": true,         // Compatibilidad con módulos CommonJS
    "skipLibCheck": true,            // Saltar verificación de archivos .d.ts
    "forceConsistentCasingInFileNames": true
  },
  "include": ["src/**/*"],            // Archivos a incluir
  "exclude": ["node_modules", "dist"] // Archivos a excluir
}
```

### Opciones importantes

- **strict**: Habilita todas las verificaciones estrictas
- **noImplicitAny**: Prohíbe `any` implícito
- **strictNullChecks**: Verifica null/undefined
- **noUnusedLocals**: Error en variables no usadas
- **noUnusedParameters**: Error en parámetros no usados

### Para proyectos específicos

**React:**
```json
{
  "compilerOptions": {
    "jsx": "react-jsx",
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "allowJs": true,
    "moduleResolution": "node"
  }
}
```

**Node.js:**
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "lib": ["ES2020"],
    "outDir": "./dist",
    "rootDir": "./src",
    "declaration": true,  // Generar .d.ts
    "sourceMap": true     // Mapas de fuente para debugging
  }
}
```

---

## 15. Errores Comunes y Mejores Prácticas

### Errores comunes

1. **Usar `any` en exceso**
   ```typescript
   // ❌ Mal
   function process(data: any) {
     return data.name; // Sin verificación de tipos
   }

   // ✅ Mejor
   function process(data: { name: string }) {
     return data.name;
   }
   ```

2. **No usar strict mode**
   - Siempre habilita `"strict": true` en tsconfig.json

3. **Ignorar errores de TypeScript**
   - No uses `// @ts-ignore` sin razón
   - Mejor arregla el tipo

4. **Type assertions incorrectos**
   ```typescript
   // ❌ Mal
   const user = {} as User; // Puede tener propiedades faltantes

   // ✅ Mejor
   const user: User = { id: '1', name: 'John', email: 'john@example.com' };
   ```

### Mejores prácticas

1. **Usa interfaces para objetos, types para todo lo demás**
2. **Define tipos explícitamente en funciones públicas**
3. **Usa utility types en lugar de redefinir tipos**
4. **Documenta tipos complejos con JSDoc**
5. **Mantén consistencia en naming (PascalCase para tipos)**
6. **Usa discriminanted unions para estados complejos**

### Patrón de diseño: Builder Pattern con tipos

```typescript
interface User {
  id: string;
  name: string;
  email: string;
  age?: number;
}

class UserBuilder {
  private user: Partial<User> = {};

  id(id: string): this {
    this.user.id = id;
    return this;
  }

  name(name: string): this {
    this.user.name = name;
    return this;
  }

  email(email: string): this {
    this.user.email = email;
    return this;
  }

  age(age: number): this {
    this.user.age = age;
    return this;
  }

  build(): User {
    if (!this.user.id || !this.user.name || !this.user.email) {
      throw new Error('Missing required fields');
    }
    return this.user as User;
  }
}

// Uso
const user = new UserBuilder()
  .id('1')
  .name('John')
  .email('john@example.com')
  .age(30)
  .build();
```

---

## 16. Testing con TypeScript

### Jest con TypeScript

```typescript
// jest.config.js
module.exports = {
  preset: 'ts-jest',
  testEnvironment: 'node',
  roots: ['<rootDir>/src', '<rootDir>/tests'],
  testMatch: ['**/__tests__/**/*.ts', '**/?(*.)+(spec|test).ts'],
};

// Ejemplo de test
import { add } from './math';

describe('Math functions', () => {
  test('add should return sum', () => {
    expect(add(2, 3)).toBe(5);
  });
});

// Con tipos
interface Calculator {
  add(a: number, b: number): number;
  multiply(a: number, b: number): number;
}

function createCalculator(): Calculator {
  return {
    add: (a, b) => a + b,
    multiply: (a, b) => a * b,
  };
}

describe('Calculator', () => {
  let calc: Calculator;

  beforeEach(() => {
    calc = createCalculator();
  });

  test('add works', () => {
    expect(calc.add(2, 3)).toBe(5);
  });

  test('multiply works', () => {
    expect(calc.multiply(2, 3)).toBe(6);
  });
});
```

### Testing React Components

```typescript
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { Button } from './Button';

describe('Button', () => {
  test('renders label', () => {
    render(<Button label="Click me" onClick={() => {}} />);
    expect(screen.getByText('Click me')).toBeInTheDocument();
  });

  test('calls onClick when clicked', async () => {
    const handleClick = jest.fn();
    const user = userEvent.setup();

    render(<Button label="Click me" onClick={handleClick} />);
    await user.click(screen.getByRole('button'));

    expect(handleClick).toHaveBeenCalledTimes(1);
  });
});
```

### Testing APIs con MSW (Mock Service Worker)

```typescript
import { rest } from 'msw';
import { setupServer } from 'msw/node';
import { fetchUser } from './api';

const server = setupServer(
  rest.get('/api/user/:id', (req, res, ctx) => {
    return res(ctx.json({ id: req.params.id, name: 'John' }));
  })
);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

describe('fetchUser', () => {
  test('returns user data', async () => {
    const user = await fetchUser('1');
    expect(user).toEqual({ id: '1', name: 'John' });
  });
});
```

---

## 17. Ejercicios Prácticos

### Ejercicio 1: Sistema de Usuarios

Crea un sistema de usuarios con los siguientes requisitos:

1. Define interfaces para `User`, `Admin`, `Customer`
2. Crea un servicio genérico para CRUD operations
3. Implementa validación con type guards
4. Usa discriminated unions para estados de usuario

```typescript
// Tu código aquí

// Ejemplo de uso esperado:
const userService = new UserService<User>();

// Crear usuario
const user = await userService.create({
  id: '1',
  name: 'John',
  email: 'john@example.com',
  role: 'customer'
});

// Buscar por ID
const found = await userService.findById('1');

// Validar tipo
if (isAdmin(found)) {
  console.log(found.permissions);
}
```

### Ejercicio 2: Hook de Formulario

Implementa un hook `useForm` tipado:

```typescript
function useForm<T extends Record<string, any>>(initialValues: T) {
  // Tu implementación
  // Debe retornar: values, errors, setValue, validate, reset
}

// Uso:
interface LoginForm {
  email: string;
  password: string;
}

function LoginComponent() {
  const { values, errors, setValue, validate } = useForm<LoginForm>({
    email: '',
    password: ''
  });

  // ...
}
```

### Ejercicio 3: API con NestJS

Crea un endpoint REST con DTOs:

```typescript
// DTOs
export class CreateProductDto {
  // Validaciones con class-validator
}

export class ProductResponseDto {
  // Sin campos sensibles
}

// Controller
@Post()
async create(@Body() dto: CreateProductDto): Promise<ProductResponseDto> {
  // Implementación
}
```

### Soluciones

*(Las soluciones estarán al final del documento o en un archivo separado)*

---

## Resumen de Prioridades

   ** Aprende en este orden:**

 1. ** Interface, Type, Union Types ** - Los usarás en cada archivo
 2. ** Async / Await con Promise<T> ** - Todo backend / frontend moderno
 3. ** Genéricos básicos ** - `Array<T>`, `Promise<T>`, componentes reutilizables
 4. ** Utility Types ** - `Partial`, `Omit`, `Pick`(los más comunes)
 5. ** React Props y Eventos ** - Si haces frontend
 6. ** DTOs en NestJS ** - Si haces backend
 7. ** Hooks tipados ** - Para React
 8. ** Type Guards ** - Para código más robusto
 9. ** Tipos Avanzados ** - Conditional types, mapped types, template literals
10. ** Configuración de TypeScript ** - tsconfig.json esencial para proyectos
11. ** Testing con TypeScript ** - Jest, testing-library para código confiable
12. ** Mejores Prácticas ** - Evita errores comunes, patrones de diseño

   ** Tip final:** No te agobies tratando de tipar TODO perfecto desde el inicio. Es normal empezar con `any` y luego refinar. Lo importante es ir entendiendo los patrones y mejorando gradualmente. Practica con los ejercicios incluidos y revisa tu código regularmente para identificar oportunidades de mejora en el tipado.
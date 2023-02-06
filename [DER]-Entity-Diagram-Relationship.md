```mermaid
erDiagram
    User ||--|| UserProfile: has
    User ||..o{ UserSession: has
    User ||..o{ UserConfirm: has
    User ||..o{ UserReset: has
```

## Expected Types

> Generic types

```ts
type Indexable = {
  id: string
}
type Updatable = Indexable & {
  timestamp: string
}
type Entity = Updatable & {
  createdAt: Date
  removedAt?: Date
}
```

> DER types

```ts
type User = Entity & {
  email: string
  password: string
}
type UserProfile = Updatable & {
  userId: User['id']
  photoURL?: string
  name: string
  country?: string
  state?: string
  city?: string
  place?: string
  number?: string
  complement?: string
  zipCode?: string
}
type UserSession = Entity & {
  userId: User['id']
  accessToken: string
  refreshToken: string
}
type UserConfirm = Indexable & {
  userId: User['id']
  code: string
  expiresIn: Date
}
type UserReset = Indexable & {
  userId: User['id']
  password: User['password']
  code: string
  expiresIn: Date
}
```
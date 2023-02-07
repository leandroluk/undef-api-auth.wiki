## Behavior

> <u>**I**</u> an user \
> <u>**I want**</u> to get my profile \
> <u>**To**</u> check if info is correct

## Description

The user can see and update own profile. To make this he need get the actual user profile info first.

## Fluxogram

```mermaid
graph TD
    start((start)) 
    -->|User| 01[Request to get *UserProfile*]
    -->|API | 02[Check if is authenticated]
    --> q01{is auth?}
    q01 -->|no | q01n([401 - Unauthorized Error])
    q01 -->|yes| 03[Check if request is valid]
    --> q02{is valid?}
    q02 -->|no | q02n([400 - Validation Error])
    q02 -->|yes| q02s[Get *UserProfile* by *accessToken*]
    --> 04[Return *UserProfile*]
    --> 05([200 - Ok])
```

## Expected Types

```ts
type Request = {
  method: 'get'
  headers: {
    authorization: `Bearer ${string}`
  }
}
type Response = {
  status: 200,
  body: {
    id: string
    timestamp: Date
    userId: string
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
}
```
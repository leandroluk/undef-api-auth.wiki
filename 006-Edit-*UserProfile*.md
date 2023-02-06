## Behavior

> <u>**I**</u> an user \
> <u>**I want**</u> to edit my profile \
> <u>**To**</u> update my info

## Description

The user is allowed to edit his user profile, being able to change information such as profile picture and his personal information.

By doing this, all information changed by the user will be saved in the system.

## Fluxogram

```mermaid
graph TD
    start((start)) 
    -->|User| 01[Request to edit profile]
    -->|API | 02[Check if is authenticated]
    --> q01{is authenticated?}
    q01 -->|no | q01e([401 - Unauthorized])
    q01 -->|yes| 03[Check if request is valid]
    --> q02{is valid?}
    q02 -->|no | q02e([400 - Validation Error])
    q02 -->|yes| q02s[Check if exists user by \n*accessToken*]
    --> q03{exists?}
    q03 -->|no | q03e([404 - Not Found Error])
    q03 -->|yes| q03s[Upsert *UserProfile* \nrelated with *accessToken*]
    --> 04([200 - Ok])
```

## Expected Types

```ts
type Request = {
  method: 'PUT'
  params: {
    id: string
  }
  body: {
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
type Response = {
  status: 200,
  body: {
    id: string
    timestamp: string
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
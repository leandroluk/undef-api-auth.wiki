## Behavior

> <u>**I**</u> an user \
> <u>**I want**</u> to logout \
> <u>**To**</u> prevent another user to use my session

## Description

When the user no longer needs to use the solution, he must log off, so the session tokens that are being used will be inactivated.

If the logoff is not done, the system will consider the tokens invalid through the expiration time of the refresh token.

## Fluxogram

```mermaid
ggraph TD
    start((start)) 
    -->|User| 01[Request to logout]
    -->|API | 02[Check if is authenticated]
    --> q01{is authenticated?}
    q01 -->|no | q01e([401 - Unauthorized])
    q01 -->|yes| 03[Check if request is valid]
    --> q02{is valid?}
    q02 -->|no | q02e([400 - Validation Error])
    q02 -->|yes| q02s[Remove *UserLogin* in db]
    --> 04([204 - No Content])
```

## Expected Types

```ts
type Request = {
  method: 'DELETE'
  headers: {
    authorization: `Bearer ${string}`
  }
}
type Response = {
  status: 204
}
```
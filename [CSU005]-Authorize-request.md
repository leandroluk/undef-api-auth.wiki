## Behavior

> <u>**I**</u> an user \
> <u>**I want**</u> to access resouces in solution \
> <u>**To**</u> do something

## Description

To access the solution's private resources, the user needs to send the access token in the header of each request. Otherwise he will be prevented from accessing such resource.

Access tokens have a lifetime of 10 minutes and after expiration.

## Fluxogram

```mermaid
graph TD
    start((start)) 
    -->|User| 01[Request to authorize request]
    -->|API | 02[Check if request is valid]
    --> q01{is valid?}
    q01 -->|no | q01e([400 - Validation Error])
    q01 -->|yes| q01s[Check if *accessToken* is expired]
    --> q02{is expired?}
    q02 -->|no | q02e([401 - Unauthorized Error])
    q02 -->|yes| q02s[Check if *UserSession* \n and *User* is active \nfor this *accessToken*]
    --> q03{is ok?}
    q03 -->|no | q03e([401 - Unauthorized Error])
    q03 -->|yes| q03s([200 - Ok])
```

## Expected Types

```ts
type Request = {
  method: 'GET'
  headers: {
    authorization: `Bearer ${string}`
  }
}
type Response = {
  status: 202
}
```
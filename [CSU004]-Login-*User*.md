## Behavior

> <u>**I**</u> an user \
> <u>**I want**</u> to login \
> <u>**To**</u> access the solution

## Description

After registering and confirm our account, the user can access the solution using the sign in form, send our email and the password. If are correct values, the user should be authorized to access the solution.

## Fluxogram

```mermaid
graph TD
    start((start)) 
    -->|User| 01[Request to sign in]
    -->|API | 02[Check if request is valid]
    --> q01{is valid?}
    q01 -->|no | q01n([400 - Validation Error])
    q01 -->|yes| q01s[Check if exists user by \n*email* and *password*]
    --> q02{exists?}
    q02 -->|no | q02n([401 - Unauthorized Error])
    q02 -->|yes| q02s[Check if user is active]
    --> q03{is active?}
    q03 -->|no | q03n([403 - Forbidden Error])
    q03 -->|yes| q03s[Check if user is confirmed]
    --> q04{is confirmed?}
    q04 -->|no | q04n([401 - Unauthorized Error])
    q04 -->|yes| q04s[Create *BearerAuth*]
    --> 05[Save *UserSession* in db]
    --> 06[Return *BearerAuth*]
    --> 07([200 - Ok])
```

## Expected Types

```ts
type Request = {
  method: 'POST'
  body: {
    email: string
    password: string
  }
}
type Response = {
  status: 200
  body: {
    type: 'Bearer'
    accessToken: string
    refreshToken: string
  }
}
```
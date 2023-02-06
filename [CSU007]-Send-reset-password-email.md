## Behavior

> <u>**I**</u> an user \
> <u>**I want**</u> to send reset password email \
> <u>**To**</u> access again the solution

## Description

The user may want to change his password both inside and outside the system, in case he forgets it.

In both cases the system will send an email with a new password to the user's login email. The system will also log off any session the user has logged in.

## Fluxogram

```mermaid
graph TD
    start((start)) 
    -->|User| 01[Request to send \n reset password email]
    -->|API | 02[Check if request is valid]
    --> q01{is valid?}
    q01 -->|no | q01n([400 - Validation Error])
    q01 -->|yes| q01s[Check if exists user by \n*email*]
    --> q02{exists?}
    q02 -->|no | q02n([404 - Not Found Error])
    q02 -->|yes| q02s[Check if exists *UserReset*]
    --> q03{exists?}
    q03 -->|yes| q03s[Update existing \n *UserReset* changing *code* \n and refreshing *expiresAt*]
    q03 -->|no | q03n[Create *UserReset* \n with old *password* *code* \n and *expiresIn*]
    q03s --> 04([200 - Ok])
    q03n --> 04
```

## Expected Types

```ts
type Request = {
  method: 'PATCH'
  body: {
    email: string
  }
}
type Response = {
  status: 200
}
```
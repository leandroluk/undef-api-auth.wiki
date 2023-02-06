## Behavior

> <u>**I**</u> an user \
> <u>**I want**</u> to reset my password \
> <u>**To**</u> access again the solution

## Description

When accessing the link received in the email to reset the password, the system will verify that the reset code is valid and that it has not yet expired, if everything is ok, the system will update the user's password, logging out any another logged session.

## Fluxogram

```mermaid
graph TD
    start((start)) 
    -->|User| 01[Request to reset password]
    -->|API | 02[Check if request is valid]
    --> q01{is valid?}
    q01 -->|no | q01n([400 - Validation Error])
    q01 -->|yes| q01s[Check if exists user by \n*email*]
    --> q02{exists?}
    q02 -->|no | q02n([404 - Not Found Error])
    q02 -->|yes| q02s[Update *User* adding \n *resetCode* and *resetTTL*]
    --> 04[Send new reset e-mail to \n *email* using *resetCode*]
    --> 05([200 - Ok])
```

## Expected Types

```ts
type Request = {
  method: 'POST'
  body: {
    userId: string
    code: string
    password: string
  }
}
type Response = {
  status: 200
}
```
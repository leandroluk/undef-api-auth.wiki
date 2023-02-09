## Behavior

> <u>**I**</u> an user \
> <u>**I want**</u> to do register \
> <u>**To**</u> access the solution

## Description

To access the solution, a user needs to submit his email to sign up.

The solution will check if the email is already in use. If it is being used, it will not allow registration using the email sent. Otherwise, this user will be registered and then the solution will send a confirmation email.

The user will then need to access their email and follow through with the email confirmation use case to proceed with the registration process.

## Fluxogram

```mermaid
graph TD
    start((start)) 
    -->|User| 01[Request to sign up]
    -->|API | 02[Check if request is valid]
    --> q01{is valid?}
    q01 -->|no | q01n([400 - Validation Error])
    q01 -->|yes| q01s[Check if *email* \n already in use]
    --> q02{in use?}
    q02 -->|yes| q02n([409 - Conflit Error])
    q02 -->|no | q02s[Add new *User* with \n sended *email*, an \nrandom *password* \n and *confirmCode*]
    --> 03[Add *UserProfile* \n to new *User*]
    --> 04[Add *UserConfirm* \n to *User*]
    --> 05[Send user confirm \n e-mail to new *User*]
    --> 06([201 - Created])
```

## Expected Types

```ts
type Request = {
  method: 'POST'
  body: {
    email: string
  }
}
type Response = {
  status: 201
}
```
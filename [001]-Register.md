## Behavior

> <u>**I**</u> an user \
> <u>**I want**</u> to do register \
> <u>**To**</u> access the solution

## Description

To access the solution, a user needs to submit his email to register.

The solution will check if the email is already in use. If it is being used, it will not allow registration using the email sent. Otherwise, this user will be registered and then the solution will send a confirmation email.

The user will then need to access their email and follow through with the email confirmation use case to proceed with the registration process.

## Fluxogram

```mermaid
graph TD
    start((start)) 
    -->|User| 01[Request to register]
    -->|API | 02[Check if request is valid]
    --> q01{is valid?}
    q01 -->|no | q01e([400 - Validation Error])
    q01 -->|yes| q01s([Check if *email* already in use])
    --> q02{in use?}
    q02 -->|yes| q02e([409 - Conflit Error])
    q02 -->|no | q02s[Add new *User* with sended \n *email*, an random *password* \n and *confirmCode*]
    --> 03[Send confirm e-mail to \n *email* using *confirmCode*]
    --> 04([201 - Created])
```
## Behavior

> <u>**I**</u> an user \
> <u>**I want**</u> to send confirmation e-mail \
> <u>**To**</u> continue editing my profile

## Description

After registering, the user will receive an email that has a validity period of 24 hours. If the confirmation is not completed, the link sent will be invalidated and to continue the process it is necessary to request the confirmation link to be sent again.

To request the resending of the confirmation email, you must send the email again in a specific link, so the solution will update the user's registration with a new confirmation code and email expiration time, sending a new link updated.

## Fluxogram

```mermaid
graph TD
    start((start)) 
    -->|User| 01[Request to resend \nconfirmation e-mail]
    -->|API | 02[Check if request is valid]
    --> q01{is valid?}
    q01 -->|no | q01n([400 - Validation Error])
    q01 -->|yes| q01s[Check if exists an user \nwith sended *email* and \nneeding confirmation]
    --> q02{exists?}
    q02 -->|no | q02n([404 - Not Found Error])
    q02 -->|yes| q02s[Check if exists confirmation]
    --> q03{exists?}
    q03 -->|yes| q03s[Update existing \n *UserConfirm* changing *code* \n and refreshing *expiresAt*]
    q03 -->|no | q03n[Edit *User* updating *password*]
    --> q03n1[Create *UserConfirm* with \n *code* and *expiresIn*]
    q03s --> 04([200 - Ok])
    q03n1 --> 04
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
## Behavior

> <u>**I**</u> an user \
> <u>**I want**</u> to confirm e-mail \
> <u>**To**</u> continue editing my profile

## Description

When accessing the link received in the email to confirm the email, the system will verify that the confirmation code is valid and that it has not yet expired, if everything is ok, the system will update the user's data by removing these 2 fields and allowing their access.

## Fluxogram

```mermaid
graph TD
    start((start)) 
    -->|User| 01[Request to \nconfirm e-mail]
    -->|API | 02[Check if request is valid]
    --> q01{is valid?}
    q01 -->|no | q01e([400 - Validation Error])
    q01 -->|yes| q01s[Check if exists non expired \n *UserConfirm* with *code*]
    --> q02{exists?}
    q02 -->|no | q02e([404 - Not Found Error])
    q02 -->|yes| q02s[Remove *UserConfirm*]
    --> 04([200 - Ok])
```

## Expected Types

```ts
type Request = {
  method: 'POST'
  body: {
    userId: string
    code: string
  }
}
type Response = {
  status: 200
}
```
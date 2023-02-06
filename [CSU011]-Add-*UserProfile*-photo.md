## Behavior

> <u>**I**</u> an user \
> <u>**I want**</u> to add photo to my profile \
> <u>**To**</u> show in solution

## Description

The user can add an image to our profile. The photo should have max 200kb's and after upload image, update *UserProfile* field with photoURL 

## Fluxogram

```mermaid
graph TD
    start((start)) 
    -->|User| 01[Request to edit profile]
    -->|API | 02[Check if is authenticated]
    --> q01{is auth?}
    q01 -->|no | q01n([401 - Unauthorized Error])
    q01 -->|yes| 03[Check if request is valid]
    --> q02{is valid?}
    q02 -->|no | q02n([400 - Validation Error])
    q02 -->|yes| q02s[Check if exists user by \n*accessToken*]
    --> q03{exists?}
    q03 -->|no | q03n([404 - Not Found Error])
    q03 -->|yes| q03s[Save binary photo \n file using *User.id*]
    --> 05[Update *UserProfile* \n with *photoURL*]
    --> 06([200 - Ok])
```

## Expected Types

```ts
type Request = {
  method: 'PATCH'
  headers: {
    authorization: `Bearer ${string}`
  }
  form: string // binary
}
type Response = {
  status: 200
}
```
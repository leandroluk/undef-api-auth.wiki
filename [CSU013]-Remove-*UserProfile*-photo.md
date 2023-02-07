## Behavior

> <u>**I**</u> an user \
> <u>**I want**</u> to remove photo from my profile \
> <u>**To**</u> omit in solution

## Description

The user can remove an image to our profile. When user request to remove photo, the original file is removed and *UserProfile* updated removing *photoURL*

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
    q03 -->|yes| q03s[Delete binary photo \n file using *User.id*]
    --> 05[Update *UserProfile* \n removing *photoURL*]
    --> 06([200 - Ok])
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
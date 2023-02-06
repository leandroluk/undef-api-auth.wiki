## Behavior

> <u>**I**</u> an user \
> <u>**I want**</u> to refresh my session \
> <u>**To**</u> continue working in solution

## Description

After the access token expires, the user needs to send the refresh token. By doing this the system will check if the refresh token is valid and not expired (expiration time is 14 days) and also see if the user is active.

If everything is ok, *UserSession* is updated with new access and expiration tokens and they are returned to the user.

## Fluxogram

```mermaid
graph TD
    start((start)) 
    -->|User| 01[Request to refresh]
    -->|API | 02[Check if request is valid]
    --> q01{is valid?}
    q01 -->|no | q01n([400 - Validation Error])
    q01 -->|yes| q01s[Check if *refreshToken* is expired]
    --> q02{is expired?}
    q02 -->|no | q02n([401 - Unauthorized Error])
    q02 -->|yes| q02s[Check if *UserSession* \n and *User* is active \nfor this *accessToken*]
    --> q03{is ok?}
    q03 -->|no | q03n([401 - Unauthorized Error])
    q03 -->|yes| q03s[Create new *BearerToken*]
    --> 03[Update *UserSession* \nwith new *BearerToken* in db]
    --> 04[Return new *BearerToken*]
    --> 05([200 - Ok])
```

## Expected Types

```ts
type Request = {
  method: 'POST'
  headers: {
    authorization: `Bearer ${string}`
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
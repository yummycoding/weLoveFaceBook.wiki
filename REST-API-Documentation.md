# Table of Contents
- [Login](#login)
- [Register](#register)
- [Change password](#change-password)
- [Change email](#change-email)
- [Send a post](#send-a-post)
- [Get posts](#get-posts)
- [Get user profile](#get-user-profile)

# API Documentation

## Login

### Target URL

`"localhost:3000" + "/authenticate"`

### Request

Method: `POST`

Example

```json
{
   "username" : "Zhuoru Li",
   "password" : "Oz65229780!"
}
```

Fields

| Elements | Descriptions                   | Type | Required |
| -------- | ------------------------------ |------| -------- |
| username | The length of username should be between 5 and 30 characters    |String|  true    |
| password | The password should be more    |String|  true    |
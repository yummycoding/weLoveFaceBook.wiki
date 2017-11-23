# Table of Contents
- [Login](#login)
- [Register](#register)
- [Change password](#change-password)
- [Change email](#change-email)
- [Send a post](#send-a-post)
- [Get posts by username](#get-posts-by-username)
- [Update post](#update-post)
- [Delete post](#delete-post)
- [Like posts](#like-posts)
- [Dislike posts](#dislike-posts)
- [Comment](#comment)
- [Response to errors](#response-to-errors)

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
| username | The username cannot be empty  |String|  true    |
| password | The password cannot be empty   |String|  true    |

### Response

Possible status: 200, 400

Message format: json

Example

`Code: 200 OK`
```json
{
    "success": true,
    "Message": "Success!"
}
```
Fields

|Elements|Description|Type|
|--------|-----------|----|
|success |The success message of this request|boolean|
|Jwt     |The newly issued json web token|string|
|message |The message returned after this request|string|

## Register

### Target URL

`"localhost:3000" + /register`

### Request

Method: `POST`

Example
```json
{
    "username": "Zhuoru Li",
    "password": "Oz65229780!",
    "email": "jdsklf@gmail.com",
    "nickname": "testName"
}
```
Fields

|Elements|Description|Type|required|
|--------|-----------|----|--------|
|username|The length of username should be between 5 and 30 characters|string|true|
|password|The length of password should be more than 8 characters and less than 20 characters|string|true|
|email|The email of user. Should be in correct email format|string|true|
|nickname|Nickname of a user|string|false|

### Response

Possible status: `Code: 200, 400`

If error occur, such as username has already exist, refer to response to errors section.

If success, a json message will be returned.

## Change password

### Target URL

`"localhost: 3000" + "/updatepassword/{id}"`

### Request

Method: PUT

### Response

Possible status: `Code: 200, 400`

If there is error, such as invalid password, see response to errors section.

If success, a json with `success: true` will be returned

## Change email

### Target URL

`"localhost: 3000" + "/updateemail/{id}"`

### Request

Method: `PUT`

### Response

Possible status: `Code: 200, 400`

If there is error, such as invalid email, refer to response to errors section.

If success, a json with `success: true` will be returned

## Send a post

### Target URL

`"localhost: 3000" + "/newPost"`

### Request

Method: `POST`

Example

```json
{
        "_id" : "5a014eaedf1a6c2ec0a654ca", 
        "title" : "This is a test post", 
        "body" : "Someone is testing", 
        "createdBy" : "Zhuoru", 
        "comments" : [ 
             "A comment by Zhenqian Guo",
             "A comment by You Zhou"
        ], 
        "dislikedBy" : [
             "Zhuoru Li"
        ], 
        "dislikes" : 1, 
        "likedBy" : [
             "Junhao Zhang"
        ], 
        "likes" : 1, 
        "createdAt" : "2017-11-07T06:11:09.817Z", 
        "__v" : 0 
}
```

|Elements|Description|Type|Required|
|--------|-----------|----|--------|
|title|The length of title should be less than 50 characters|string|true|
|body|The length of body should be less than 500 characters|string|true|
|createdBy|The author of post|string|false|
|createdAt|The created time of post|Date|false|
|likes|The number of likes of the post|number|false|
|likedBy|The list of users who like this post|Array|false|
|dislikes|The number of dislikes|number|false|
|dislikedBy|List of dislikes of the post|Array|false|
|comments|Comments and commentator of this post|json|false|
|img|The image attached by this post|string|false|

### Response

Possible: `Code: 200, 400`

If error occurs, such as invalid body or title, see response to errors section.

If success, a json message with `success: true` will be returned.

## Get posts by username

### Target URL

`"localhost: 3000" + "/getHomePosts/{username}"`

### Request

Method: `GET`

### Response

Possible status: `Code: 200, 400`

If there is an error, such as invalid username, see response to errors section.

If success, a json message with `success: true` will be returned.

## Update post

### Target URL

`"localhost: 3000" + "/updatePost"`

### Request

Method: `PUT`

### Response

Possible status: `Code: 200, 400`

If there is an error, see response to errors section.

If success, a json message with `success: true` will be returned.

## Delete post

### Target URL

`"localhost: 3000" + "deletePost/{id}"`

Method: `DELETE`

### Response

Possible status: `Code: 200, 400`

If there is an error, see response to errors section.

If success, a json message with `success: true` will be returned.

## Like posts

### Target URL

`"localhost: 3000" + "/likePostOrCancelLike/{username}"`

### Request

Method: `PUT`

### Response

Possible status: `Code: 200, 400`

If there is an error, see response to errors section.

If success, a json message with `success: true` will be returned.

## Dislike posts

### Target URL

`"localhost: 3000" + "/dislikePost"`

### Request

Method: `PUT`

### Response

Possible status: `Code: 200, 400`

If there is an error, see response to errors section.

If success, a json message with `success: true` will be returned.

## Comment

### Target URL

`"localhost: 3000" + "/comment"`

### Request

Method: `POST`

Example

```json
{
    "body": "This is a comment",
    "commentator": "Zhuoru Li"
}
```

Fields

|Elements|Description|Type|Required|
|--------|-----------|----|--------|
|body|The content of this comment|string|true|
|commentator|The username of this comment|string|true|

### Response

Possible status: `Code: 200, 400`

If there is an error, see response to errors section.

If success, a json message with `success: true` will be returned.

## Response to errors

### General error message

|Fields|Type|
|-------|-------|
|success|boolean|
|message|string|

### All the possible returned messages

|success|message|
|-------|-------|
|false|Post title is required|
|false|Post body is required|
|false|Post creator is required|
|true|Post saved successfully|
|false|No posts found|
|false|No post id is provided|
|false|Not a valid post id|
|false|Post id was not found|
|false|Unable to authenticate user|
|false|You are not authorized to edit this blog post|
|false|Please ensure the form is filled out properly|
|true|Your post was updated successfully|
|false|No id provided|
|false|Invalid id|
|true|Post deleted successfully|
|false|Cannot find post using post id provided|
|true|Add liked post|
|false|You already disliked this post|
|false|Could not authenticate user|
|false|Post was not found|
|false|No comment provided|
|false|User not found|
|true|Comment saved|












 


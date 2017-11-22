# Contents

- [Login](#login)
- [Register](#register)
- [Functionality](#functionality)

## Login

- Input the username and password that you register in sign up page
- Automatically check if username and password are valid
- After login successfully, it will jump to individual page

## Register

- Register a new user in our system
- User information will be stored in database automatically

## Functionality

### Add a new user

#### Description

Every user has the schema like the picture below. After registering a new user, password after hashing will be stored in the database. The friend field is used to store the friends of users. Fields like "emaileditable" and "passwordeditable" are used to update the information of users if necessary.

#### User schema
```json
{ 
       "_id" : "5a014eaedf1a6c2ec0a654cb", 
       "username" : "Zhuoru", 
       "password" : "$2a$10$PjjT3R2bjzZ5lj2ct3Bn.Op7HfL5nHGcM53e6ZD6rJ8OVBw29o6yy", 
       "email" : "lizhuoru19940423@gmail.com", 
       "emaileditable" : false, 
       "passwordeditable" : false, 
       "friend" : [ 
            "Zhenqian Guo",
            "You Zhou",
            "Junhao Zhang"   
       ], 
       "__v" : 0 
}
```

### Authenticate user

During the process of authentication, we use json web token as middleware. When registering a new user or logging in, jwt will generate a random string and pass the string to the browser. Browser will keep this specific string for a period of time. For more information of jwt, you can click [here](https://jwt.io)

# End to End Testing

## What do e2e test cover?
Currently, it covers registration, editing user profile and post-related functions (send post, like and comment)

## How to start
To start e2e testing, mount our application first:

`mongod`

`ng build -w` under frontend folder

`nodemon server.js` under backend folder


then change your working directory to frontend folder and type in command line:

`ng e2e --no-serve`

Don't forget to add the --no-serve option, which stop the test from automatically mount the application again.

The reason is that we use backend file server.js to mount our application, thus the automatically mounted application using `ng serve` does not work (which only starts front end). 

## Things need to notice
Every time before you do e2e testing, you should change 

```javascript
// in signup.e2e-spec.ts
var newusername = "e2etest23";
var newemail =    "e2etest23@ufl.edu";
// in editprofile.e2e-spec.ts
var username =  "e2etest23";
var email_old = "e2etest23@ufl.edu";
var email_new = "e2etest23@gmail.com";
// in postfunction.e2e-spec.ts
let username:string = 'e2etest23';
```
all variables listed above to a new one, easily, you can change all 23 to 24.

in order to avoid conflicts such as register a user that already exists. 
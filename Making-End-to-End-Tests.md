# End to End Testing

## What do e2e test cover?



## Test commands
To start e2e testing, mount our application first:

`mongod`

`ng build -w` under frontend folder

`nodemon server.js` under backend folder


then change your working directory to frontend folder and type in command line:

`ng e2e --no-serve`

Don't forget to add the --no-serve option, which stop the test from automatically mount the application again.

The reason is that we use backend file server.js to mount our application, thus the automatically mounted application using `ng serve` does not work (which only starts front end). 

## Things need to notice
Every time before you do e2e testing, you should change the username and email variables in all *-spec.ts files to a new one (which is defined at the beginning of each file), in order to avoid conflicts such as register a user that already exists. 
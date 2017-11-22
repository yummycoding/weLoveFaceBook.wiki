## Overview

The way mean can provide fullstack functionality within a single package is by providing server and client (public) functionality within each one of the packages we use in a system

## Basic Structure

```
/ backend
  / config                           # Mongodb configuration 
  / models                           # User and post models
  / routes                           # RestAPI goes here
  / test                             # This folder includes all the test code
  / server.js                        # Start backend server
```

## Config

```
/ config
  / database.js                      # Mongodb setup
  / passport.js                      # passport middleware
```

## Models

```
/ models
  / post.js                          # Post schema
  / user.js                          # User schema
```

## Routes

```
/ routes
  / posts                            # Http requests for posts
  / users                            # Handle http requests for users
```

## Test

Type `npm test` and program will ran test automatically.
```
/ test
  / postTest                         # Test post APIs
  / userTest                         # Test user APIs
```
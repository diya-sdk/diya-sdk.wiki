#Service : Authentication

The authentication service aims to authenticate a user based on a username and a password, create and manage users.

## Authenticate
### query
```json
{
    "service":"auth",
    "func":"Authenticate",
    "data":{
        "user": "username",
        "password": "userPassword"
    }
}
```
### answers
#### Success
```json
{
    "service": "auth",
    "func": "Authenticate",
    "data":{
        "authenticated": true
    }
}
```
#### Failure
```json
{
    "service": "auth",
    "func": "Authenticate",
    "data":{
        "authenticated": false
    }
}
```
### Implementation
```js
var cmdAuthenticate = new diya.auth.Authenticate("MyUser", "MyPassword", function(authenticated){
    if(authenticated){
        console.log("User authenticated");
    }else{
        console.log("Cannot authenticate user");
    }
});

session.exec(cmdAuthenticate);
```
## Create User
### query
```json
{
    "service":"auth",
    "func":"CreateUser",
    "data":{
        "user": "username",
        "password": "userPassword",
        "email": "my.email@server.com"
    }
}
```
### answers
#### success
```json
{
    "service":"auth",
    "func":"CreateUser",
    "data":{
        "created": true
    }
}
```
#### failure
```json
{
    "service":"auth",
    "func":"CreateUser",
    "data":{
        "created": false,
        "err": "ErrorDetails"
    }
}
```


#Service : Authentication

The authentication service aims to authenticate a user based on a username and a password.

## Protocol
### Authenticate
#### query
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
#### answers
##### Success
```json
    {
        "service": "auth",
        "func": "Authenticate",
        "data":{
            "authenticated": true
        }
    }
```
##### Failure
```json
    {
        "service": "auth",
        "func": "Authenticate",
        "data":{
            "authenticated": false
        }
    }
```
### Create User
#### query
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
#### answers
##### success
```json
    {
        "service":"auth",
        "func":"CreateUser",
        "data":{
            "created": true
        }
    }
```
##### failure
```json
    {
        "service":"auth",
        "func":"CreateUser",
        "data":{
            "created": false
            "err": "ErrorDetails"
        }
    }
```
## Implementation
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

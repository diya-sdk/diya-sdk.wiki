#Service : Authentication

The authentication service aims to authenticate a user based on a username and a password.

## Protocol
### Message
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
### Answers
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

## Implementation

```js
    var cmdAuthenticate = new diya.auth.Authenticate("MyUser", "MyPassword", function(authenticated){
        if(authenticated){
            console.log("User authenticated");
        }else{
            console.log("Cannot authenticate user");
        }
    });

    node.exec(cmdAuthenticate);
```

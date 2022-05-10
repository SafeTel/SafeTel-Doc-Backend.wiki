# DataModels: Authentification.LostPassword

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Reset Password Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Authentification.LostPassword#reset-password-protocol)
- [Update Lost Password Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Authentification.LostPassword#update-lost-password-protocol)


## Reset Password Protocol

### ResetPasswordProtocol.Request

> Format:
```JSON
{
    "email": "$RVemail"
}
```

> Description des Right Values:
```
RVemail:
Definition: Email linked to the account.
Type: string
```

> Example:
```JSON
{
    "email": "safetel@doc.com"
}
```

### ResetPasswordProtocol.Response

> Format:
```JSON
{
    "mailsent": $RVmailsent
}
```

> Description des Right Values:
```
RVmailsent:
Definition: Status of the mail
Type: bool
```

> Example:
```JSON
{
    "mailsent": true
}
```

---

## Update Lost Password Protocol

### UpdateLostPassword.Request

> Format:
```JSON
{
	"token": "$RVtoken",
	"password": "$RVpassword"
}
```

> Description des Right Values:
```
RVtoken:
Definition: JWT, from the Rset Password uri
Type: string

RVpassword:
Definition: New password
Type: string
```

> Example:
```JSON
{
	"token": "place jwt here",
	"password": "$newpassword"
}
```

### UpdateLostPassword.Response

> Format:
```JSON
{
	"passwordupdated": $RVpasswordupdated
}
```

> Description des Right Values:
```
RVpasswordupdated:
Definition: Status of the password
Type: bool
```

> Example:
```JSON
{
	"passwordupdated": true
}
```

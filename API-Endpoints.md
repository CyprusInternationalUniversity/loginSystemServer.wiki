Following Endpoint we are mainly using:

### Customer Endpoints
```
get /customers/{id}
Find a model instance by {{id}} from the data source.
```

```
post /customers
Create a new instance of the model and persist it into the data source.
```

```
patch /customers/{id}
Patch attributes for a model instance and persist it into the data source.
```

```
put /customers/{id}
Replace attributes for a model instance and persist it into the data source.
```

```
delete /customers/{id}
Delete a model instance by {{id}} from the data source.
```

```
post /customers/change-password
Change a user's password.
```

```
post /customers/login
Login a user with username/email and password.
```

```
post /customers/logout
Logout a user with access token.
```

```
post /customers/reset
Reset password for a user with email.
```

```
post /customers/reset-password
Reset user's password via a password-reset token.
```

same endpoint goes for the **User model** and customer model is derived from user model.
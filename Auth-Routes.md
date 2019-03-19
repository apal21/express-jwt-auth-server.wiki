# Auth Routes

## Create a new user
```
POST /auth/register
```
* Required Roles: `None`

**Input Body**

```javascript
{
    "email": "apal@example.com",
    "password": "123456",
    "name": "Apal Shah"
}
```

**Success Response**

```javascript
{
    "message": "User created successfully",
    "meta": {
        "role": "user",
        "_id": "7adc98c4-ed7e-4081-80ca-390aa0fdc357",
        "email": "apal@example.com",
        "password": "$2a$10$zzszj37izNh7nkPyBuXBp.HmBpy4LCHvKDGn4vdQdnvkvOUM72sr.",
        "name": "Apal Shah",
        "createdAt": "2019-03-18T17:16:54.676Z",
        "updatedAt": "2019-03-18T17:16:54.676Z",
        "__v": 0
    },
    "statusCode": 200
}
```

***

## Login and get a token
```
POST /auth/login
```

* Required Roles: `None`

**Input Body**

```javascript
{
    "email": "apal@example.com", // Required
    "Password": "123456",  // Required
    "config": {
        "exp": 1552990940,  // Optional
        "sub": "subject"  // Optional
    }
}
```

**Success Response**

```javascript
{
    "message": {
        "token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjQ2NTk5ZGI0LWE4ZTctNGUxYS1hN2I4LTQwNGU5OGQyODA3ZSIsImp0aSI6IjE5Y2FlYmZjLTA1MWItNDVhZi05NTFiLTNjMmYyODQ3ZjBlMyIsInJvbGUiOiJ1c2VyIiwiaWF0IjoxNTUyOTgyMzk5LCJleHAiOjE1NTI5ODU5OTl9.cvutv560JrvlpXGKg-4qFC5e2Y0QAWJOMgZyvVKKI77_40b5p02tCCysFWjjJUPz6vEy2Vb-O2yH9hQ6hcphIQwixuG1mfAfrHam6VLXvioFkBAYQMdLUqfdSUlQ644_-cHFETZk-eOHkvvu3_bA3wcXMA7Verd2h6e1MH577vrf8hqF6n9edJYeHlOQmzODlntgrqA2iJQYyM2nqLoF-t4ZjkTRSgR5av01cItfbF-c2rOYp4INCAzPqeuo4qL7JLk04SldjUNvJTzQvkg10xUlDpAx3fmaKSxUpu_DHJ5VCmx2ozFZ6okf3cTn3-PLl7g0ZS1SRDpN6DI8WrFqx6Q3Z4MToTmQfhgqvjYXeHGU8_tV5-OQgEvOdOLtCrV0R4YFZN7jlNhKORSy_RtNyJKz2Xs-m9GMCn1891EXEHBS2aAVAYKAzVPd-RV3DKXzYl5YupqiggIxil_yjsG9F7kVyXzEhstGSlfZNZb5De8882zUdDCIPgaWeWIdhSaS69HODi6Odc8LR8PT-ceitFGmQ1U0S9Esixim2VIqXoAXWvIqvmVqApa6oS_Ns3KxhZixw5VO_SAvvXVMXHnNG-p2YL_PSuROADWIerYBe1joc9GL05swenB4qBHrg_UgsQmRl6fWSfLWij_ZAAL-LEFPD-axm2NnvbuE-XpZgXk"
    },
    "statusCode": 200
}
```

***

## Forgot Password
```
POST /auth/forgot
```

* Required Roles: `None`

**Input Body**

```javascript
{
    "email": "apal@example.com"
}
```

**Success Response**

```javascript
{
    "message": "Confirmation email sent successfully",
    "statusCode": 200
}
```

***

## Reset Password
```
POST /auth/reset/:id
```

* Required Roles: `None`

**Input Body**

```javascript
{
    "email": "apal@example.com",
    "password": "12345678",
    "resetPassword": "12345678"
}
```

**Success Response**

```javascript
{
    "message": "Password Updated Successfully",
    "statusCode": 200
}
```

***

## Logout
```
POST /auth/logout
```

* Required Roles: `user`, `admin`

**Success Response**

```javascript
{
    "message": "Successfully deleted the key",
    "statusCode": 200
}
```

***

## Verify a Token
```
POST /auth/verify
```

* Required Roles: `user`, `admin`

**Success Response**

```javascript
{
    "message": "token is valid",
    "statusCode": 200
}
```
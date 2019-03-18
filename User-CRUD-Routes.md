# User CRUD Routes

## List all Users
```
GET /users
```
* Required roles: `admin` 

**Success Response**

```json
{
    "message": [
        {
            "role": "admin",
            "_id": "46599db4-a8e7-4e1a-a7b8-404e98d2807e",
            "email": "admin@company.com",
            "password": "$2a$10$PFw3rfPGfjk2fPFIOmPY8.dOd8qVg/lOCl2YkSGgyELFsuSCvUEre",
            "name": "John Doe",
            "createdAt": "2019-03-07T17:47:18.882Z",
            "updatedAt": "2019-03-18T09:09:47.726Z",
            "__v": 0,
            "resetPassword": null
        },
        {
            "role": "user",
            "_id": "01418a33-fe0a-4a01-ab92-4f2e73d6c5d2",
            "email": "alan@gmail.com",
            "password": "$2a$10$GIXUNR.yPBG6Wes1W7goOuZsLffyOlmRcFh.MNa7o4HJ1QdEfGGOW",
            "name": "Alan Smith",
            "createdAt": "2019-03-15T08:09:43.044Z",
            "updatedAt": "2019-03-15T08:09:43.044Z",
            "__v": 0
        }
    ],
    "statusCode": 200
}
```

***

## Create New User
```
POST /users
```
* Required roles: `admin` 

**Input Body**

```json
{
    "email": "apal@example.com",
    "password": "123456",
    "name": "Apal Shah"
}
```

**Success Response**

```json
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

## Get a specific User's data

```
GET /users/:id
```
* Required roles: `admin`

**Success Response**

```json
{
    "message": {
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

## Update a User
```
PUT /users/:id
```
Conceptually, this works like a `PATCH` method
* Required roles: `admin`

**Input Body**

```json
{
    "email": "apal@example.com",
    "password": "123456",
    "name": "Apal"
}
```

**Success Response**

```json
{
    "message": {
        "role": "user",
        "_id": "7adc98c4-ed7e-4081-80ca-390aa0fdc357",
        "email": "apal@example.com",
        "password": "$2a$10$msz6SCWrfeA7z/XZjPDzT.nHrspjavsek0ObCd4cvkg9Vveqsyx8u",
        "name": "Apal",
        "createdAt": "2019-03-18T17:16:54.676Z",
        "updatedAt": "2019-03-18T17:33:22.639Z",
        "__v": 0
    },
    "statusCode": 200
}
```

***

## Delete a User
```
DELETE /users/:id
```
* Required roles: `admin`

**Success Response**

```json
{
    "message": "User deleted successfully",
    "meta": {
        "role": "user",
        "_id": "01418a33-fe0a-4a01-ab92-4f2e73d6c5d2",
        "email": "apal@example.com",
        "password": "$2a$10$GIXUNR.yPBG6Wes1W7goOuZsLffyOlmRcFh.MNa7o4HJ1QdEfGGOW",
        "name": "Apal",
        "createdAt": "2019-03-15T08:09:43.044Z",
        "updatedAt": "2019-03-15T08:09:43.044Z",
        "__v": 0
    },
    "statusCode": 200
}
```
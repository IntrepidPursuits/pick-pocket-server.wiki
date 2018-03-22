## Create User - POST /users

Requirements: 
- `userId`: id of new user, must be alphanumeric and unique
- `combination`: combination of new user's lock, may only contain digits 1-6

Example request:

```json
POST /users
Content-Type: application/json

{
    "userId": "BenHanscom",
    "combination": "[1,2,3,4]"
}
```

Example response (success):

```json
{
    "token": "e117c602-da71-11e6-ba3e-a66e6dc7839b"
}
```

Example response (error):

```json
{
    "error": "<ERROR TEXT>"
}
```

## Get All Users - GET /users

Example request:

```json
GET /users
Content-Type: application/json
```

Example response (success):

```json
{
    "result": [
        {
            "userId": "JackBlack",
            "combinationLength": 4
        },
        {
            "userId": "Paul",
            "combinationLength": 3
        },
        {
            "userId": "JohnM",
            "combinationLength": 4
        },
        {
            "userId": "Jimmy",
            "combinationLength": 4
        }
    ]
}
```
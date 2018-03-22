## POST /picklock/:username

Requirements: 
- `username`: user ID of lock owner
- `token`: unique identifier created by the server when a new user is added
- `guess`: combination to check against lock code

Example request:

```json
POST /picklock/Paul
Content-Type: application/json

{
    "token": "1e32c098-93cf-11e7-8bf1-e29045b92989",
    "guess": "[2,3,2]"
}
```

Example response:

```json
{
    "result": {
        "close": 0,
        "correct": 3
    }
}
```
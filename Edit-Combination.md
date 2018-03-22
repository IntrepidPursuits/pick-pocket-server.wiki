## POST /edit-combination

Requirements: 
- `token`: unique identifier created by the server when a new user is added
- `userId`: user ID of lock owner
- `combination`: the new lock combination

Example request:

```json
POST /edit-combination
Content-Type: application/json

{
    "token": "888d1d12-da75-11e6-ba3e-a66e6dc7839b",
    "userId": "JohnM",
    "combination": "[1,3,3,3]"
}
```

Example response:

```json
{
  "response": "success"
}
```
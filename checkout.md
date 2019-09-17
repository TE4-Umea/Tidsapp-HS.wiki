URL `POST /api/checkout`

Check out as client.

Request
```javascript
{
    "token": "CB23C3395153D2414CE7FF22F925776DBF72BF309",   /* Login token */
}
```

Response success
```javascript
{
    "success": true,        /* If the action was successful */
    "checked_in": false      /* If the user was checked in (otherwise checked out) */
}
```

Response fail
```javascript
{
    "success": false,
    "reason": "Invalid token"
}
```
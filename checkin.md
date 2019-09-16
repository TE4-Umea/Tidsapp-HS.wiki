URL `POST /api/checkin`

Check in as client. With or without a project.

Request
```javascript
{
    "token": "CB23C3395153D2414CE7FF22F925776DBF72BF309",   /* Login token */
    "project": "Time Rest"                                  /* Name of the project, can be empty */
}
```

Response success
```javascript
{
    "success": true,        /* If the action was succesfull */
    "checked_in": true      /* If the user was checked in (otherwise checked out) */
}
```

Response fail
```javascript
{
    "success": false,
    "reason": "Invalid token"
}
```
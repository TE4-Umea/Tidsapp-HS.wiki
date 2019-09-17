URL `POST /api/project`

Get information about a specific project.

Request
```javascript
{
    "token": "CB23C3395153D2414CE7FF22F925776DBF72BF309",      /* Login token */
    "project": "time rest"  /* Name of the project where you want to get info */
}
```
Response success
```javascript
{
    "success": true,        /* If the action was succesfull */
    "info_sent": true       /* If the username was valid and information was given */
}
```
Response failure
```javascript
{
    "success": false,
    "reason": "Invalid token, invalid project"
}
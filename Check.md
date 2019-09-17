URL `POST /api/project`

Get information about a specific project.

Request
```javascript
{
    "token": "CB23C3395153D2414CE7FF22F925776DBF72BF309",      /* Login token */
}
```
Response success
```javascript
{
    "success": true,        /* If the action was successful */
    "checked_in": true, false        /* True if the token was valid and user checked out, otherwise false */
    "checked_out": true, false       /* True if the token was valid and user checked in, otherwise false  */
}
```
Response failure
```javascript
{
    "success": false,
    "reason": "Invalid token"
}
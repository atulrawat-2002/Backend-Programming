# status code from server

200 - Request successful and response can contians the resource

201 - Request successful and new data created on the server

400 - Bad request
The clien sent the invalid data or the reques format is wrong

401 - Unauthorized
Authentication is required or failed

403 - Forbidden
user is authenticate but not allowed to access the resource

404 - Not found
The requested resource does not exist on server

500 - Internal server error
The server failed to process a valid request
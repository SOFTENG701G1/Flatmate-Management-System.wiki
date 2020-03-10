## Logging in
To login, a request with a username and password needs to be made to the api/user/login endpoint. On successful login, an object containing a jwt token is returned.

If the username/password combination does not match an existing user, a Not Found or a Forbidden error is returned

## Subsequent Requests Requiring Authorization
On subsequent requests that require authorization, this token needs to be passed in the request headers to the server. This has the following format:

`header: {
Authorization: "Bearer <jwt-token-here>"
}
`
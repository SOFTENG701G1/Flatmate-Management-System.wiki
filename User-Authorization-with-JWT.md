## Logging in
To login, a request with a username and password needs to be made to the api/user/login endpoint. On successful login, an object containing a jwt token is returned.

If the username/password combination does not match an existing user, a Not Found or a Forbidden error is returned

## Subsequent Requests Requiring Authorization
On subsequent requests that require authorization, this token needs to be passed in the request headers to the server. This has the following format:

`header: {
Authorization: "Bearer <jwt-token-here>"
}
`

## Get a logged in User on the backend
If you're writing a backend controller, you may want to get a User object for the current User making that request.

Here's a simple example of that:

1. Extract the claims from the HttpContext (note: Make sure the controller is a subclass of Controller)
2. Get the username claim
3. Get the corresponding user from the database (note: You'll need a DB context object)


       ```[HttpGet("whoami")]
        [Authorize]
        public ActionResult<string> WhoAmI()
        {
            FlatManagementContext context = new FlatManagementContext();

            var identity = HttpContext.User.Identity as ClaimsIdentity;
            var username = identity.FindFirst(ClaimTypes.Name).Value;
            var user = context.User.First(user => user.UserName == username);

            return user.Email;
        }```

Notes: You need the [Authorize] tag before the method which tells .NET Core that requests have to have an approriate Authorization: header with a valid JWT token. 
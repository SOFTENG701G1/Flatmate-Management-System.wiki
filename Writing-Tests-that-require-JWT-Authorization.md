# Test Setup

To get around JWT Authorization, and imitate already being logged in for when running tests, you need to set up a new HttpContext object for the Controller that is being tested, and create a new identity for that HttpContext, containing the username of the user you are pretending to be logged in as.

The code would look like the following:

```
DefaultHttpContext httpContext = new DefaultHttpContext();
GenericIdentity MyIdentity = new GenericIdentity("User");
ClaimsIdentity objClaim = new ClaimsIdentity(new List<Claim> { new Claim(ClaimTypes.NameIdentifier, "InsertIdHere") });

_flatController = new FlatController(_context);
_flatController.ControllerContext = new ControllerContext();
_flatController.ControllerContext.HttpContext = httpContext;
```

Where _flatController is our Controller object that we are testing the methods of, and "InserIdHere" is to be replaced with the ID of the user we are pretending to be logged in as. You will need your controller to be a field, in order for the other tests to be able to access it. From there, in each of your tests you can call your controller field, and use it to call the different methods in the controller as normal.

**This block needs to be placed in the [Setup] method of your test suite**
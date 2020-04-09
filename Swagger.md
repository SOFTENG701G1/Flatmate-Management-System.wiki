# Swagger UI

* Swagger is a way for developers to test their api endpoints, and also acts as a documentation center for API's created.

* It allows software engineers to save time on documentation as much of it is auto generated

* It's comprehensible for developers and non-developers. Anyone can have input into the design of the API, because it is clearly mapped in a user-friendly UI.

* It's easily adjustable. This makes it great for testing and debugging API problems.

# Using Swagger 

Upon starting up the WebApiBackend, the swagger interface will open up in the browser automatically, and you will be presented with a similar looking page.

![image](https://user-images.githubusercontent.com/42757966/76844949-f2758480-68a2-11ea-8b8f-4c363dfc2986.png)

Since every api endpoint is authorised (besides user), in order to test the endpoints in swagger you will first have to obtain a JWT token otherwise all requests will result in a 401 unauthorised error. This can be done by logging in through the log in endpoint and entering a correct username/password in the body.

![image](https://user-images.githubusercontent.com/42757966/76845219-66179180-68a3-11ea-9a20-2e9e69c4b8cf.png)

You will receive a response body which contains the JWT token which can be used to authenticate

![image](https://user-images.githubusercontent.com/42757966/76845357-9f500180-68a3-11ea-91d7-18aff32027a3.png)

Once the JWT token is obtained, click the authorise button

![image](https://user-images.githubusercontent.com/42757966/76845459-cb6b8280-68a3-11ea-9dfa-d405c381da8a.png)

And then enter "Bearer <JWTToken>" (e.g. `Bearer eyJhbGciOiJIUzI1NiI...`)

![image](https://user-images.githubusercontent.com/42757966/76845515-dc1bf880-68a3-11ea-8793-885392e3d6d0.png)

Now all endpoints should be accessible 




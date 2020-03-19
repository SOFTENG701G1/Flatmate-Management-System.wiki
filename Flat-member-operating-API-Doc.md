## All flat member operating API endpoints require authorization to enable authorization to follow these steps

1. Call the user Login endpoint
2. retrieve the token from the response of the login
3. add "Bearer <jwt token>" to the Authorisation Header field
4. Send the Payment API request


# /api/Flat/display
Method: GET

Description: This method is used to get all the members in the flat that the logged-in user live in

## Response
example request URL: https://localhost:44394/api/Flat/display

STATUS CODE: 200
	
Response body
```
 [
   {
     "userName": "BeboBryan",
     "firstName": "Bryan",
     "lastName": "Ang",
     "email": "BryanAng@Gmail.com"
   },
   {
     "userName": "TonOfClay",
     "firstName": "Clay",
     "lastName": "Ton",
     "email": "ClayTon@Gmail.com"
   },
   {
     "userName": "TreesAreGreen",
     "firstName": "Teresa",
     "lastName": "Green",
     "email": "GreenTrees@Yahoo.com"
   },
   {
     "userName": "YinWang",
     "firstName": "Yin",
     "lastName": "Wang",
     "email": "YinWang@qq.com"
   }
 ]
```
# /api/Flat/AddUserToFlat/username
Method: GET

Description: This method is used to add one user with his username to the flat that the logged-in user lives in 
The result code meaning enum
```
        /// <summary>`
        /// 0  Default/Nothing`
        /// 1  Success`
        /// 2  NoUser`
        /// 3  NoFlat`
        /// 4  UserAlreadyInFlat`
        /// 5  UserInOtherFlat`
        /// </summary>`
```
## Response
example request URL: https://localhost:44394/api/Flat/AddUserToFlat/TestUser2

STATUS CODE: 200 OK
```
{
  "addedUser": {
    "id": 999,
    "userName": "TestUser2",
    "firstName": "Test",
    "lastName": "Test",
    "dateOfBirth": "1984-02-09T00:00:00",
    "phoneNumber": null,
    "email": null,
    "medicalInformation": null,
    "bankAccount": null,
    "hashedPassword": "AQAAAAEAACcQAAAAEBuR1UrmeN466pDREWZHZ7uy8RkhO80iPlMes0vvrWQ4tNEtOIjXQBqyiIAXfnHTFg=="
  },
  "resultCode": 1
}
```
# /api/Flat/creatflat/
Method: GET

Description: This method is used to add one user with his username to the flat that the logged-in user lives in 


## Response
example request URL: https://localhost:44394/api/Flat/creatflat/

STATUS CODE: 200 OK
```
{
  "flatMembers": [
    {
      "id": 0,
      "userName": "string",
      "firstName": "string",
      "lastName": "string",
      "dateOfBirth": "2020-03-19T07:16:09.584Z",
      "phoneNumber": "string",
      "email": "string",
      "medicalInformation": "string",
      "bankAccount": "string",
      "hashedPassword": "string"
    }
  ]
}
```

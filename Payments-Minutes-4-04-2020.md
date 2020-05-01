Attendees: Michelle, Daria, Thomas, Devashish
Agenda:
* Figure out why API calls done via Swagger result in 'Unauthorised'
* Split the work

Payments: 
* It appears that the payments are correctly fetched from the backend into the app already
* Swagger requires a Bearer token for requests that require the user to be logged in
* In order to add a payment the API requires the users id, but there is no call to get the users id
  * The call is to be done on the whole list of users ids rather than on each one of them individually
* Unclear why POST payment API call requires IDs in the header rather than the body

UX:
* User should be able to select the flat members for the payment instead of manually entering the nicknames
* There should be a calendar widget for selecting start/end dates
* Frequency should be chosen via a dropdown menu
* Account and PaidTo field must not be hardcoded
  * This requires changes to the Payment data model

Outcome:
* Daria to create an API call for getting UserIDs
* Devashish and Thomas to work on using that call to create a new payment
* Michelle to change the contributors input method
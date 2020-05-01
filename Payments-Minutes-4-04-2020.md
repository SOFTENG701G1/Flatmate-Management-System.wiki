Agenda:
* Figure out why API calls done via Swagger result in 'Unauthorised'
* Split the work

Payments: 
* It appears that the payments are correctly fetched from the backend into the app already
* Swagger requires a Bearer token for requests that require the user to be logged in
* In order to add a payment the API requires the user id, but there is no call to get the user's id
* Unclear why POST payment API call requires IDs in the header rather than the body

Outcome:
* Daria to create an API call for getting UserID of the current user
* Devashish and Thomas to work on using that call to create a payment
* Michelle to fix the styling
Users should be able to download the app from the app store, search for nearby doctors, and book an appointment with the doctor.


# APIs 

## User
PUT `api/user`. It creates the user in the system, generates the user id, and returns the user id after the successful creation of the user.
* Input: userToken, firstName, lastName, emailAddress, contactPhoneNumber, login system
* Output: success - true or false, userId

POST `api/user`. It allows users to modify user information such as email address, phone number, etc.

* Input: userToken, firstName, lastName, emailAddress, contactPhoneNumber, timestamp
* Output: success - true or false, userId

GET `api/user`. The returns user's profile information; it will be used for the "view profile" feature on the app

* Input query string parameter: userId
* Output: all user info from the database

DELETE `api/user`. User deletion from the system

POST `api/user/confirm`. Confirms user registration through OTP

POST `api/user/service`. see all booked services current or in the past

POST `api/user/service/booking`. this will allow the user to book a service i.e. doctor visits or doctor online call or medicine delivery etc.
* INPUT: userId, serviceType, timestamp, requestedDate, requestedTime, providerId (optional)
* OUTPUT: orderId, providerId

PUT `api/user/service/booking`. Allows the user to modify the request

DELETE `api/user/service/booking`. Allows the user to cancel the request

POST `api/user/service/provider/accept`. Allows user to accept or reject the service provider

POST `api/user/service/provider/feedback`. Allows user to provide feedback to the service provider

POST `api/user/service/booking/confirm`. Confirms the booking through OTP

## Provider

POST `api/provider`. Add a provider

PUT `api/provider`. Modify a provider info

DELETE `api/provider`. Delete the provider

GET `api/provider?providerId=<>`.  Returns the provider info from the database. Provide nothing but doctors or medical professionals

POST `api/providers`. Returns all service providers
* INPUT: location and serviceType
* OUTPUT: providers. It would be a complex object having all providers in an array

GET `api/provider/status`. Provides status of the provider - i.e. where is he now, accepted/rejected, etc.

POST `api/provider/accept`. Accepts or Reject a service request from the customer (in our case from the user)


## Location
POST `api/location/services`. This will return all allowable services in the area where the customer lives so the customer's location information will be required.

* Input: userId, location. Location will be a complex object having few other fields
* Output: Services - this will be a complex object having all fields of services in the area




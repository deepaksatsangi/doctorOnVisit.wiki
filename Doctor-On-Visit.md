Users should be able to download the app from the app store, search for nearby doctors, and book an appointment with the doctor.

# Application MVP (Most Valuable Product) features

1. The user should be able to view all types of services available in his/her area.
1. The user should be able to view all service providers of the selected service.
1. The user should be allowed to select a service sub-type within the selected service. For example, the service is a Doctor Call, and the Sub-service type is: a "Phone Call with a doctor, "Video call with a doctor", "Chat with a doctor", or "Doctor visit home".
1. The user must be asked to log in or ask to register before requesting for booking. After successful login and registration user must return back to the same place where he was for booking.
1. The user must be asked to add payment information before requesting for booking - i.e. Paytm, etc.
1. The user must be able to see the price tag of the service while booking the service.
1. The service provider should be able to close the service.
1. The user should be able to book a service provider for service for the given date and time or current time.
1. The user should be able to modify or cancel the service booked, and the service which open (not closed).
1. The user should be able to see where the service provider is: i.e. if the request subtype is "visit home" then the user should be able to track the service provider and see ETA.
1. Ask the user to provide feedback about the service provider.
1. The system must identify near-to-user service providers if the service type is "Visit Home" and send a notification to the service provider to accept the booking.
1. The provider should be able to see the notification on Provider's App and that someone in the service call is waiting.
1. The service provider should be able to accept the service call and confirm his ETA.
1. The user must have the option to see the assigned service provider, who accepted the service
1. The user must be able to cancel the assigned service provider.
1. The user must have the option to choose additional services after the close of one existing service - i.e. selecting prescription delivery at home or asking for additional related services.
1. The user should be able to view all types of services available in his/her area.
1. The user should be able to view all service providers of the selected service.
1. The user should be allowed to select a service sub-type within the selected service. For example, the service is a Doctor Call, and the Sub-service type is: a phone call or video call or chat with a doctor, or asking a doctor to visit the home.
1. The user must be asked to log in or ask to register before requesting for booking. After successful login and registration user must return back to the same place where he was for booking.
1. The user should be able to book a service provider for service for the given date and time or current time.
1. The user should be able to modify or cancel the service booked, and the service which open (not closed).
1. The user should be able to see where the service provider is: i.e. if the request subtype is "visit home" then the user should be able to track the service provider and see ETA.
1. The system must identify near-to-user service providers if the service type is "visit home" and send a notification to the service provider to accept the booking.
1. The provider should be able to see the notification on Provider's App and that someone in the service call is waiting.
1. The service provider should be able to accept the service call and confirm his ETA.
1. The user must have the option to see the assigned service provider, who accepted the service
1. The user must be able to cancel the assigned service provider.
1. The user must have the option to choose additional services after the close of one existing service - i.e. selecting prescription delivery at home or asking for additional related services.
1. While closing the service provider should be able to rate the user.
1. After closing the service, the payment must be processed.
1. After payment is processed, the service closed message should appear to the user.
1. After closing the user must be able to rate (1 to 5) the service provider.
1. After closing ask the user to provide feedback about the service provider.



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




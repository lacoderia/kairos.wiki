# General   
## Response   
The response for all services follows the JSON API standard with the following structure:  
- {"resource":{"attribute":"value"}} OR
- {"resources":[{"attribute":"value"},{"attribute":"value"}]} OR
- {"errors":[{"id":"identifier","title":"description"}]}

Examples:  

`{"user":{"id":1, "first_name":"Arnulfo", "last_name":"Quimare", "email":"usuario_prueba@email.com", "classes_left":2,"last_class_purchased":"2016-03-09T21:33:54.386Z","picture":"url","uid":"XID3423423"}}`

`{"errors":[{"id":"not_found","title":"Not found record not found"}]}`

# Services  
## Authentication  
### Login  
POST /users/sign_in  
Logins a user  
**Parameters:**
- user = a user object
    - email (string)
    - password (string)   

**Result data:**  
- user: {id, first_name, last_name, external_id, sponsor_external_id, placement_external_id, phone, active, email, transaction_number}   
- headers: {access-token, uid, client, expiry, token-type}   

### Logout  
GET /logout  
Logs out a user  

### Session  
GET /session   
Obtains the logged user's session, if there's any  

**Parameters(obtained by sign up or sign in):**  
- headers: {access-token, uid, client, expiry, token-type}   

**Result data structure:**  
- user: {id, first_name, last_name, external_id, sponsor_external_id, placement_external_id, phone, active, email, transaction_number}  

### Password recovery  
POST /users/password   
Sends the request for password recovery  
**Parameters:**  
- utf8 = with value "V" (string)
- user = a user object
    - email (string)   

**Result data structure:**  
- user: {id, first_name, last_name, email, active}     
- token

### Password change  

The reset password e-mail will include the link: to http://parana.com?reset_password_token=[TOKEN]. The form should be submitted following these parameters:   

PUT /auth/password   
Changes the password  
**Parameters:**  
- utf8 = with value "V" (string)
- user = a user object
    - reset_password_token (string)
    - password (string)
    - password_confirmation (string)   

**Result data structure:**  
- user: {id, first_name, last_name, external_id, sponsor_external_id, placement_external_id, phone, active, email, transaction_number}   

### Register  

POST /users/sign_up   
Registers a new user. NOTE: It does not log in a user automatically, the user needs to be activated by the admin.  

**Parameters:**
- internal = a boolean outside the user object, to know if it comes from an internal or external source
- user = a user object
    - first_name (string)
    - last_name (string)
    - email (string)
    - external_id (string)
    - sponsor_external_id (string)
    - placement_external_id (string)
    - phone (string)
    - transaction_number (string)
    - password (required, string)
    - password_confirmation (required, string)   

**Result data structure:**  
- user: {id, first_name, last_name, external_id, sponsor_external_id, placement_external_id, phone, active, email, transaction_number}   
- headers: {access-token, uid, client, expiry, token-type}   

## User  
### By external ID  
GET /users/by_external_id  
Gets a user by its external id (of the external system)  
**Parameters:** 
- external_id (integer)   

**Result data:**  
- user: {id, first_name, last_name, external_id, sponsor_external_id, placement_external_id, phone, active, email, transaction_number}   

## Shipping Address   
### Create  
POST /shipping_addresses  
Creates a shipping address for the logged in user  
**Parameters(obtained by sign up or sign in):**  
- headers: {access-token, uid, client, expiry, token-type}   
- shipping address: { address (string), zip (string), country (string), state (string), location (string)}  

**Result data:**  
- shipping address: {id, address, zip, country, state, location}   

### Update  
PUT /shipping_addresses/[shipping_address_id]
Updates a shipping address for the logged in user   
**Parameters(obtained by sign up or sign in):**  
- headers: {access-token, uid, client, expiry, token-type}   
- shipping address: { address (string), zip (string), country (string), state (string), location (string)}  

**Result data:**  
- shipping address: {id, address, zip, country, state, location}   

## Shipping Address   
### Create  
POST /invitations  
Creates and sends an invitation for the logged in user   
**Parameters(obtained by sign up or sign in):**  
- headers: {access-token, uid, client, expiry, token-type}   
- invitation: { recipient_name (string), recipient_email (string), user_id (int)}  

**Result data:**  
- invitation: {id, recipient_name, recipient_email, user_id, token, used}   

### By user  
GET /invitations/by_user   
Gets the invitations created by the logged in user  
**Parameters(obtained by sign up or sign in):**  
- headers: {access-token, uid, client, expiry, token-type}

**Result data:**  
- invitations (array): [{id, recipient_name, recipient_email, user_id, token, used}]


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
- user: {id, first_name, last_name, external_id, sponsor_external_id, placement_external_id, phone, active, email}   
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
- user: {id, first_name, last_name, email, classes_left, last_class_purchased, picture, uid, active, coupon, credits}  
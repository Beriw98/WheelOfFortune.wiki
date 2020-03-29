# POST /register

## Request:
```json
{
"username": "",
"email": "",
"password": "",
}
```
## Response: 
```json
{
"data": "",
"error": ""
}
```
**success**: true

**error**: wiadomość z powodem błędu

# GET/getUser

## Request:

pusty

## Response: 


```json
{
"data": {
   "id": "",
   "username": "",
   "email": "",
   "roles": []
},
"error" : ""
}
```
**success**: dane użytkownika

**error**: ?

# PUT/updateUser  

## Request:
```json
{
"username": "",
"email": "",
"password": ""
}
```
## Response: 
```json
{
"data": "",
"error": ""
}
```
**success**: true

**error**: wiadomość z powodem błędu



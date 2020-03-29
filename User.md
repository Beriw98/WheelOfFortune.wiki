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
```json
{
"username": ""
}
```
## Response: 


```json
{
"data": {
"username": "",
"email": "",
"password": ""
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



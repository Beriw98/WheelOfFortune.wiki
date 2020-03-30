***Gdy użytkownik nie jest zalogowany zwracany jest komunikat "Auth required"***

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

Edytujemy hasło, email

## Request:
```json
{
"email": "",
"passwordOld": "",
"passwordNew": ""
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



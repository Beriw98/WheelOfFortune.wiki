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

Jakie pola chcemy dać do edytowania? 

## Request:
```json
{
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



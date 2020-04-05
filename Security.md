# POST /login

## Request:
```json
{
"username": "",
"password": ""
}
```
## Response: 

**zalogowano**: true

**błąd**: wiadomość z powodem błędu

# POST /loginGuest

## Request: 

pusty

## Response: 

```json
{
   "data" : {
      "username": "",
      "id": ""
   },
   "error": ""
}
```


# POST /logout

## Request:

pusty

## Response:

pusty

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

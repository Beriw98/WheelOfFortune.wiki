Welcome to the WheelOfFortune wiki!
# POST /register

## Request:
```json
{
"username": "",
"email": "",
"password": "",
"passwordRepeat": ""
}
```
## Response: 

**success**: true

**error**: wiadomość z powodem błędu

# GET/users/{id}  
(jako id np. username)

## Request:
```json
{
"username": ""
}
```
## Response: 

**success**: 
```json
{
"username": "",
"email": "",
"password": ""
}
```

**error**: ?

# PUT/users/{id}  
(jako id np. username)

## Request:
```json
{
"username": "",
"email": "",
"password": ""
}
```
## Response: 

**success**: true

**error**: wiadomość z powodem błędu



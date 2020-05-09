# GET /roomList

## Request

brak

## Response

```json
"Tu będzie json"
```

# POST /createRoom

## Request 

```json
{
"name": "",
"maxPeople": "",
"password": ""
}
```

## Response
```json
{
"data":{
   "id": "",
   "name": "",
   "maxPeople": "",
   "password": "",
   "peopleInRoom": "",
   "adminId": ""
},
"error": ""
}
```
# POST /enterRooom

## Request 

```json
{
"roomId": ""
}
```
## Response 
```json
{
"data": "",
"error": "" 
}
```
**Success** true

**Error** false, jeśli już jest max osób 

# GET /room/{id}

## Request 

brak

## Response 
```json
{
"data":{
   "id": "",
   "name": "",
   "maxPeople": "",
   "password": "",
   "peopleInRoom": "",
   "adminId": ""
},
"error": ""
}
```

# POST /exitRoom

## Request

pusty

## Response
```json
{
"data": true,
"error": ""
}
```

# POST /room/{id}/sendMessage

## Request 

```json
{
"message": ""
}
```


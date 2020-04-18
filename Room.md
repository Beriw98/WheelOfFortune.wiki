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
{
"id": "",
"name": "",
"maxPeople": "",
"password": "",
"peopleInRoom": "",
"adminId": ""
}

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
***Success*** true

***Error*** false, jeśli już jest max osób 

# GET /room/{id}

## Request 

brak

## Response 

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

# POST /exitRoom

## Request

pusty

## Response
{
"data": true,
"error": ""
}





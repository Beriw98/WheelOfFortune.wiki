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

# POST /acceptFriendRequest

## Request
```json
{
"friendRequestId": ""
}
```

## Response
```json
{
"data": true,
"error": ""
}
```

# POST /removeFriend

## Request

```json
{
"friendId": ""
}
```

## Resposne 

```json
{
"data": true,
"error": ""
}
```

# POST /sendFriendRequest

## Request

```json
{
"friendId": ""
}
```

## Response

```json
{
"data": true,
"error": ""
}
```

# POST /rejectFriendRequest

## Request
```json
{
"friendRequestId": ""
}
```

## Response
```json
{
"data": true,
"error": ""
}
```

# GET /friendList

# Request 

brak 

# Response

```json
{
"data": [
   {
      "id": "",
      "name": ""
   }
],
"error": ""
}
```

# GET /friendRequestList

# Request 

brak 

# Response

```json
{
"data": [
   {
      "id": "",
      "senderName": ""
   }
],
"error": ""
}
```

# GET /getStats

## Request 

brak

## Response

```json
{
"data": {
   "lastGames": {
      "today": 0,
      "yesterday": 0,
      "twoDaysAgo": 0
   },
   "totalGamesCount": 0,
   "totalPointsCount": 0,
   "totalGuessedWords": 0,
   "totalWonGames": 0
},
"error": ""
}
```
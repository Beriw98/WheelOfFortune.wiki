# GET / drawWord

## Request

brak

## Response

```json
{
   "data": {
      "word": "",
      "category": ""
   },
   "error": ""
}
```

# POST /room/{id}/startGame

## Request

```json
{
"maxPoints": ""
}
```

## Response

```json
{
   "data": {"word":{
      "word": "",
      "category": ""
   },
"players": [],
"maxPoints": "",
"turn": {}
},
   "error": ""
}
```

# POST /room/{id}/spin

## Request

```json
{
"angle": ""
}
```

## Reponse

```json
{
   "data": true,
   "error": ""
}
```

# POST /room/{id}/letter

## Request

```json
{
"letter": ""
}
```
## Reponse

```json
{
   "data": true,
   "error": ""
}
```

# POST /room/{id}/points

## Request

```json
{
"playerId": "",
"points": ""
}
```

## Reponse

```json
{
   "data": true,
   "error": ""
}
```

# POST /room/{id}/guess

## Request

```json
{
"guessed": "",
"playerId": "Tylko jeśli guessed = true"
}
```

## Reponse

```json
{
   "data": true,
   "error": ""
}
```

# POST /room/{id}/newWord

## Request

brak

## Reponse

```json
{
   "data": true,
   "error": ""
}
```

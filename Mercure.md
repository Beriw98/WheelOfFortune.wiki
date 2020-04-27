**{id}** to zawsze id pokoju w którym się znajduje gra

# /roomInfo/{id}

Lista userów w pokoju

xxx

Start gry:

```json
{
"word": ""
}
```

# /gameInfo/{id}

## Możliwe opcje:

Zakręcenie kołem:

```json
{
"angle": ""
}
```

Zgadnięcie literki:

```json
{
"letter": ""
}
```

Próba zgadnięcia hasła:

```json
{
"guessed": true
}
```

true: zgadnięte hasło, pokazać

false: próba zgadnięcia hasła, pokazać wiadomość, że próbował i się nie udało

Nowe słowo:

```json
{
"word": "" 
}
```

Update punktów

```json
{
"points": "Lista graczy z punktami"
}
```

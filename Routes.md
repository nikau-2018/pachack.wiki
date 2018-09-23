## Routes

(all preceded by /api/v1)

### POST /auth/register

```
{
  "username": "Foople",
  "password": "Worfle"
}
```

### POST /auth/login

```
{
  "username": "Foople",
  "password": "Worfle"
}
```

### GET auth/logout

### GET lunchboxes
### GET lunchboxes/:id

### POST lunchboxes

```
{
  "userId": 12345
}
```

## PUT lunchboxes/:id

```
{
  protein: 54321
}
```

or (to remove):

```
{
  produce: null
}
```

## DELETE lunchboxes/:id
## Routes

(all preceded by /api/v1)

### POST /auth/register

```
REGISTER_PENDING
REGISTER
REGISTER_ERROR
```

### POST /auth/login

```
LOGIN_PENDING
LOGIN
LOGIN_ERROR
```

### GET auth/logout

```
LOGOUT_PENDING
LOGOUT
LOGOUT_ERROR
```

### GET lunchboxes
### GET lunchboxes/:id

Should these return the lunchboxes for the current user? Should we use the same actions to get one lunchbox that we use to get a list of them?

```
GET_LUNCHBOXES_PENDING
GET_LUNCHBOXES
GET_LUNCHBOXES_ERROR
```

### POST lunchboxes

```
CREATE_LUNCHBOX_PENDING
CREATE_LUNCHBOX
CREATE_LUNCHBOX_ERROR
```

## PUT lunchboxes/:id

```
UPDATE_LUNCHBOX_PENDING
UPDATE_LUNCHBOX
UPDATE_LUNCHBOX_ERROR
```

## DELETE lunchboxes/:id

```
DELETE_LUNCHBOX_PENDING
DELETE_LUNCHBOX
DELETE_LUNCHBOX_ERROR
```
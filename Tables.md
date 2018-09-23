## users

```
id
username
age
hash
```

## lunchboxes

```
id
user_id _(FK: users.id)_
protein _(FK: foods.id)_
produce _(FK: foods.id)_
grains _(FK: foods.id)_
dairy _(FK: foods.id)_
other _(FK: foods.id)_
created_at
updated_at
```

## foods

```
id
name
category_id _(FK: categories.id)_
```

## categories

```
id
name
```
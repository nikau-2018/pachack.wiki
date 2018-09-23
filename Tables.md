## users

| Column   | Type    | Constraints |
| -------- | ------- | ----------- |
| id       | integer | PK          |
| username | string  | UNIQUE      |
| age      | integer |             |
| hash     | string  |             |


## lunchboxes


| Column     | Type      | Constraints  |
| ---------- | --------- | ------------ |
| id         | integer   | PK           |
| user_id    | integer   | FK: users.id |
| protein    | integer   | FK: foods.id |
| produce    | integer   | FK: foods.id |
| grains     | integer   | FK: foods.id |
| dairy      | integer   | FK: foods.id |
| other      | integer   | FK: foods.id |
| created_at | timestamp |              |
| updated_at | timestamp |              |


## foods

| Column      | Type    | Constraints       |
| ----------- | ------- | ----------------- |
| id          | integer | PK                |
| name        | string  |                   |
| category_id | integer | FK: categories.id |


## categories

| Column | Type    | Constraints |
| ------ | ------- | ----------- |
| id     | integer | PK          |
| name   | string  |             |
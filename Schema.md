## users

| column name | data type | validations |
|---|---|---|
| id | integer  | not null, primary key |
| email | string | not null, index, unique |
| password_digest  | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## notes

| column name | data type | validations |
|---|---|---|
| id | integer  | not null, primary key |
| title | string | not null |
| body | text | |
| password_digest  | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## notebook

|column name | data type | validations |
|---|---|---|
| id | integer  | not null, primary key |
| name | string | not null |

| author_id | integer | not null, index, foreign key|
| created_at | datetime | not null |
| updated_at | datetime | not null |


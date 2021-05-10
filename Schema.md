## users

| column name | data type | validations |
|---|---|---|
| id | integer  | not null, primary key |
| email | string | not null, index, unique |
| password_digest  | string | not null |
| session_token | string | not null, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* Users have many notes
* Users have many notebooks

## notes

| column name | data type | validations |
|---|---|---|
| id | integer  | not null, primary key |
| title | string | not null |
| body | text | |
| notebook_id | integer | foreign key |
| author_id | integer | not null, index, foreign key|
| created_at | datetime | not null |
| updated_at | datetime | not null |

* notes belong to an author
* notes belong to a notebook
* notes have many tags

## notebook

|column name | data type | validations |
|---|---|---|
| id | integer  | not null, primary key |
| name | string | not null |
| author_id | integer | not null, index, foreign key|
| created_at | datetime | not null |
| updated_at | datetime | not null |

* notebooks belong to an author
* notebooks have many notes

## tags

|column name | data type | validations |
|---|---|---|
| id | integer  | not null, primary key |
| name | string | not null |
| author_id | integer | not null, index, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* tags belong to an author
* tags have many notes


## note_tags

|column name | data type | validations |
|---|---|---|
| id | integer  | not null, primary key |
| note_id | integer  | not null, index, foreign key |
| tag_id | integer  | not null, index, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* note_tags belong to a note
* note_tags belong to a tag


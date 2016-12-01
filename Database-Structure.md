##PostgreSQL Structure


###Categories

| Name | Type | null | Default | PK-FK |
| ---- | ---------- | ----------- | ---- | ---- |
| id | integer | not null | - | PK |
| name | varchar(255) | not null | - | - |
| create_date | datetime | not null | current date | - |
| delete_date | datetime | null | - | - |


###Skill

| Name | Type | null | Default | PK-FK |
| ---- | ---------- | ----------- | ---- | ---- |
| id | integer | not null | - | PK |
| name | varchar(255) | not null | - | - |
| description | varchar(255) | null | - | - |
| id_category | int | not null | - | FK id categories |
| create_date | datetime | not null | current date | - |
| delete_date | datetime | null | - | - |

###Job Position

| Name | Type | null | Default | PK-FK |
| ---- | ---------- | ----------- | ---- | ---- |
| id | integer | not null | - | PK |
| name | varchar(255) | not null | - | - |
| description | varchar(255) | null | - | - |
| id_category | int | not null | - | FK id categories |
| create_date | datetime | not null | current date | - |
| delete_date | datetime | null | - | - |

###Config

| Name | Type | null | Default | PK-FK |
| ---- | ---------- | ----------- | ---- | ---- |
| name | varchar(55) | not null | - | PK |
| value | varchar(255) | not null | - | - |
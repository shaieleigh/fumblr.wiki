# [Fumblr Schema](https://drawsql.app/appacademy/diagrams/fumblr/embed)

![Fumblr Schema](https://raw.githubusercontent.com/shaieleigh/First-Solo-Full-Stack-Project-Fumblr-aA-Week-16/master/fumblrSchema4.png)

## Users Table

| Column Name | Data Type | Specifics |
| ---         | ---       | ---       |
| id          | integer   | primary key, unique, non-nullable |
| email       | varchar   | unique, non-nullable |
| hashedPassword | varchar | unique, non-nullable |

email- unique: true, allow null: false

hashedPassword- unique: true, allow null: false

Users Table has a One to Many relationship with Blog Table

## Blogs

| Column Name | Data Type     | Specifics |
| ---         | ---           | ---       |
| id          | integer       | primary key, unique, non-nullable |
| title       | varchar       | nullable  |
| blog        | text(for now) | non-nullable |
| description | varchar       | nullable  |
| mediaUrl    | varchar       | nullable  |
| userId      | integer       | non-nullable |
| blogType    | enum          | non-nullable |

title- allow null:true

blog- allow null:false

description- allow:true

mediaUrl- allow null:true

userId- references User Table's ID 

blogType- allow null:false, enum: 'audio', 'video', 'image', 'quote', 'text', 'giphy'

Blog Table has a Many to One relationship with UsersTable



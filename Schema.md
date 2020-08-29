# [Fumblr Schema](https://drawsql.app/appacademy/diagrams/fumblr/embed)

![Fumblr Schema](https://raw.githubusercontent.com/shaieleigh/First-Solo-Full-Stack-Project-Fumblr-aA-Week-16/master/Screenshot%20(304).png)

## Users Table

| Column Name | Data Type | Specifics |
| ---         | ---       | ---       |
| id          | integer   | primary key, unique, non-nullable |
| fullName    | varchar   | non-nullable |
| email       | varchar   | unique, non-nullable |

## Blogs

| Column Name | Data Type     | Specifics |
| ---         | ---           | ---       |
| id          | integer       | primary key, unique, non-nullable |
| blog        | text(for now) | non-nullable |
| userId      | integer       | non-nullable |


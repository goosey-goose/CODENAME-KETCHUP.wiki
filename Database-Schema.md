## `users`

| column | data type | details |
| ---| --- | --- |
| id | integer | not null, primary key |
| user | string | not null, unique |
| email   | string | not null, unique |
| hashedPassword | binary | not null |
| bio   | text | not null |
| **profilePicLink | string | not null |

## `tv_shows`
| column | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| title | string | not null |
| description | text | not null |
| rating | integer | not null |

** We will add more columns depending on API

Watched
id SERIAL PRIMARY KEY
userId FK (many to many)
tvshowId FK (many to many)

WantToWatch
id SERIAL PRIMARY KEY
userId FK (many to many)
tvshowId FK (many to many)

Review
id SERIAL PRIMARY KEY
userId INT FK (review belongs to user)
content TEXT
number_rating INT
tvShowId INT FK (review belongs to show)
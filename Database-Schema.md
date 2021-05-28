## `users`

| column | data type | details |
| ---| --- | --- |
| id | integer | not null, primary key |
| user | string | not null |
| email   | string | not null |
| hashedPassword | binary | not null |
| bio   | string | not null |
| **profilePicLink | string | not null |

Users
id SERIAL PRIMARY KEY
user VARCHAR UNIQUE
email VARCHAR UNIQUE
hashedPassword STRING.BINARY
bio TEXT
profilePicLink(?)

TV Shows
id SERIAL PRIMARY KEY
(depends on public api)
title
description
rating
...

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
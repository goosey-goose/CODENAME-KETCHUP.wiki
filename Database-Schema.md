## `users`

| column | data type | details |
| ---| --- | --- |
| id | integer | not null, primary key |
| user | string | not null, unique |
| email   | string | not null, unique |
| hashedPassword | binary | not null |
| bio   | string | not null |
| **profilePicLink | string | not null |

## `tvShows`

| column | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| title | string | not null |
| description | string | not null |
| rating | integer | not null |

* More columns will be added depending on API

## `watched`

| column | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| userId | integer | not null |
| tvShowId | integer | not null |

* `userId` references `users` table
* `tvShowId` references `tvShows` table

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
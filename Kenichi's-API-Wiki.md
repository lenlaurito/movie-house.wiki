# Movie House Wiki
## Table of Contents
 - **[Movie](#movie)**
   - [View all Movies](#view-all-movies)
   - [View Movie](#view-movie)
   - [Create Movie](#create-movie)
   - [Update Movie](#update-movie)
   - [Delete Movie](#delete-movie)
 - **[Cinema](#cinema)**
   - [View all Cinemas](#view-all-cinemas)
   - [View Cinema](#view-cinema)
   - [Create Cinema](#create-cinema)
   - [Update Cinema](#update-cinema)
   - [Delete Cinema](#delete-cinema)
 - **[Schedule](#schedule)**
   - [View all Schedules](#view-all-schedules)
   - [View Schedule](#view-schedule)
   - [Create Schedule](#create-schedule)
   - [Update Schedule](#update-schedule)
   - [Delete Schedule](#delete-schedule)

# Movie 

### View all Movies
* #### Request
GET: `/api/v1/movie`

Params: offset, max, name, genre

Body:
-none-

* #### Response
HTTP Status: `200 OK`

Body: 
```json
{
  "id": 1,
  "name": "The Lego Movie",
  "genre": genreType.ANIMATION,
  "duration": 120,
  "description": "All about legos..." 
}
```
| name                   | description                                                     |
|------------------------|-----------------------------------------------------------------|
| id                     | The id of the movie.                                            |
| name                   | The name of the movie.                                          |
| genre                  | The genre of the movie. (values are based on GenreType enum)    |
| duration               | The duration of the movie.                                      |
| description            | The description of the movie.                                   |   

### View Movie
* #### Request
GET: `/api/v1/movie/{movieId}`

Params: 

Body:
-none-

* #### Response
HTTP Status: `200 OK`

Body: 
```json
{
  "id": 1,
  "name": "The Lego Movie",
  "genre": genreType.ANIMATION,
  "duration": 120,
  "description": "All about legos..." 
}
```
| name                   | description                                                     |
|------------------------|-----------------------------------------------------------------|
| id                     | The id of the movie.                                            |
| name                   | The name of the movie.                                          |
| genre                  | The genre of the movie. (values are based on GenreType enum)    |
| duration               | The duration of the movie.                                      |
| description            | The description of the movie.                                   | 

### Create Movie
* #### Request
POST: `/api/v1/movie`

Params: 

Body:
```json
{
  "name": "The Lego Movie",
  "genre": genreType.ANIMATION,
  "duration": 120,
  "description": "All about legos..." 
}
```
| name                   | description                                                  | required | type      |
|------------------------|--------------------------------------------------------------|----------|-----------|
| name                   | The name of the movie.                                       | true     | String    |
| genre                  | The genre of the movie.                                      | true     | GenreType |
| duration               | The duration of the movie.                                   | true     | Integer   |
| description            | The description of the movie.                                | false    | String    |

* #### Response
HTTP Status: `201 CREATED`

Body: 
```json
{
  "id": 1,
  "name": "The Lego Movie",
  "genre": genreType.ANIMATION,
  "duration": 120,
  "description": "All about legos..." 
}
```
| name                   | description                                                     |
|------------------------|-----------------------------------------------------------------|
| id                     | The id of the movie.                                            |
| name                   | The name of the movie.                                          |
| genre                  | The genre of the movie. (values are based on GenreType enum)    |
| duration               | The duration of the movie.                                      |
| description            | The description of the movie.                                   | 

### Update Movie
* #### Request
PUT: `/api/v1/movie/{movieId}`

Params: 

Body:
```json
{
  "name": "The Lego Batman Movie",
  "genre": genreType.ANIMATION,
  "duration": 120,
  "description": "All about lego Batman..." 
}
```
| name                   | description                                                  | required | type      |
|------------------------|--------------------------------------------------------------|----------|-----------|
| name                   | The name of the movie.                                       | true     | String    |
| genre                  | The genre of the movie.                                      | true     | GenreType |
| duration               | The duration of the movie.                                   | true     | Integer   |
| description            | The description of the movie.                                | false    | String    |

* #### Response
HTTP Status: `200 OK`

Body: 
```json
{
  "id": 1,
  "name": "The Lego Batman Movie",
  "genre": genreType.ANIMATION,
  "duration": 120,
  "description": "All about lego Batman..." 
}
```
| name                   | description                                                     |
|------------------------|-----------------------------------------------------------------|
| id                     | The id of the movie.                                            |
| name                   | The name of the movie.                                          |
| genre                  | The genre of the movie. (values are based on GenreType enum)    |
| duration               | The duration of the movie.                                      |
| description            | The description of the movie.                                   | 

### Delete Movie
* #### Request
POST: `/api/v1/movie/{movieId}`

Params: 

Body:
-none-

* #### Response
HTTP Status: `204 NO CONTENT`

Body: 
-none-

***

# Cinema 

### View all Cinemas
* #### Request
GET: `/api/v1/cinema`

Params: offset, max, type

Body:
-none-

* #### Response
HTTP Status: `200 OK`

Body: 
```json
{
  "id": 1,
  "name": "Cinema 1",
  "type": cinemaType.STANDARD
}
```
| name                   | description                                                     |
|------------------------|-----------------------------------------------------------------|
| id                     | The id of the cinema.                                           |
| name                   | The name of the cinema.                                         |
| type                   | The type of cinema. (values are based on CinemaType enum)       |  

### View Cinema
* #### Request
GET: `/api/v1/cinema/{cinemaId}`

Params: 

Body:
-none-

* #### Response
HTTP Status: `200 OK`

Body: 
```json
{
  "id": 1,
  "name": "Cinema 1",
  "type": cinemaType.STANDARD
}
```
| name                   | description                                                     |
|------------------------|-----------------------------------------------------------------|
| id                     | The id of the cinema.                                           |
| name                   | The name of the cinema.                                         |
| type                   | The type of cinema. (values are based on CinemaType enum)       | 

### Create Cinema
* #### Request
POST: `/api/v1/cinema`

Params: 

Body:
```json
{
  "name": "Cinema 1",
  "type": cinemaType.STANDARD 
}
```
| name                   | description                                                 | required | type       |
|------------------------|-------------------------------------------------------------|----------|------------|
| name                   | The name of the cinema.                                     | true     | String     |
| type                   | The type of the cinema.                                     | true     | CinemaType |

* #### Response
HTTP Status: `201 CREATED`

Body: 
```json
{
  "id": 1,
  "name": "Cinema 1",
  "type": cinemaType.STANDARD 
}
```
| name                   | description                                                     |
|------------------------|-----------------------------------------------------------------|
| id                     | The id of the cinema.                                           |
| name                   | The name of the cinema.                                         |
| type                   | The type of cinema. (values are based on CinemaType enum)       | 

### Update Cinema
* #### Request
PUT: `/api/v1/cinema/{cinemaId}`

Params: 

Body:
```json
{
  "name": "Cinema 2",
  "type": cinemaType.IMAX
}
```
| name                   | description                                                 | required | type       |
|------------------------|-------------------------------------------------------------|----------|------------|
| name                   | The name of the cinema.                                     | true     | String     |
| type                   | The type of the cinema.                                     | true     | CinemaType |

* #### Response
HTTP Status: `200 OK`

Body: 
```json
{
  "id": 1,
  "name": "Cinema 2",
  "type": cinemaType.IMAX 
}
```
| name                   | description                                                     |
|------------------------|-----------------------------------------------------------------|
| id                     | The id of the cinema.                                           |
| name                   | The name of the cinema.                                         |
| type                   | The type of cinema. (values are based on CinemaType enum)       | 

### Delete Cinema
* #### Request
POST: `/api/v1/cinema/{cinemaId}`

Params: 

Body:
-none-

* #### Response
HTTP Status: `204 NO CONTENT`

Body: 
-none-

***

# Schedule 

### View all Schedules
* #### Request
GET: `/api/v1/schedule`

Params: offset, max, date, movie

Body:
-none-

* #### Response
HTTP Status: `200 OK`

Body: 
```json
{
  "id": 1,
  "movieId": 2,
  "cinemaId": 3,
  "startDateTime": "2017-01-01 10:00 +0800",
  "endDateTime": "2017-01-31 00:00 +0800"
}
```
| name                   | description                                                     |
|------------------------|-----------------------------------------------------------------|
| id                     | The id of the cinema.                                           |
| movieId                | The id of the movie showing for this schedule.                  |
| cinemaId               | The id of the cinema used for this schedule.                    |
| startDateTime          | The starting screening date and time.                           |
| endDateTime            | The ending screening date and time.                             |

### View Schedule
* #### Request
GET: `/api/v1/schedule/{scheduleId}`

Params: 

Body:
-none-

* #### Response
HTTP Status: `200 OK`

Body: 
```json
{
  "id": 1,
  "movieId": 2,
  "cinemaId": 3,
  "startDateTime": "2017-01-01 10:00 +0800",
  "endDateTime": "2017-01-31 00:00 +0800"
}
```
| name                   | description                                                     |
|------------------------|-----------------------------------------------------------------|
| id                     | The id of the cinema.                                           |
| movieId                | The id of the movie showing for this schedule.                  |
| cinemaId               | The id of the cinema used for this schedule.                    |
| startDateTime          | The starting screening date and time.                           |
| endDateTime            | The ending screening date and time.                             |

### Create Schedule
* #### Request
POST: `/api/v1/schedule`

Params: 

Body:
```json
{
  "movieId": 2,
  "cinemaId": 3,
  "startDateTime": "2017-01-01 10:00 +0800",
  "endDateTime": "2017-01-31 00:00 +0800"
}
```
| name                   | description                                                    | required | type    |
|------------------------|----------------------------------------------------------------|----------|---------|
| movieId                | The id of the movie showing for this schedule.                 | true     | Integer |
| cinemaId               | The id of the cinema used for this schedule.                   | true     | Integer |
| startDateTime          | The starting screening date and time.                          | true     | Date    |
| endDateTime            | The ending screening date and time.                            | true     | Date    |

* #### Response
HTTP Status: `201 CREATED`

Body: 
```json
{
  "id": 1,
  "movieId": 2,
  "cinemaId": 3,
  "startDateTime": "2017-01-01 10:00 +0800",
  "endDateTime": "2017-01-31 00:00 +0800" 
}
```
| name                   | description                                                     |
|------------------------|-----------------------------------------------------------------|
| id                     | The id of the cinema.                                           |
| movieId                | The id of the movie showing for this schedule.                  |
| cinemaId               | The id of the cinema used for this schedule.                    |
| startDateTime          | The starting screening date and time.                           |
| endDateTime            | The ending screening date and time.                             |

### Update Schedule
* #### Request
PUT: `/api/v1/schedule/{scheduleId}`

Params: 

Body:
```json
{
  "movieId": 4,
  "cinemaId": 5,
  "startDateTime": "2017-02-01 10:00 +0800",
  "endDateTime": "2017-02-28 00:00 +0800"
}
```
| name                   | description                                                    | required | type    |
|------------------------|----------------------------------------------------------------|----------|---------|
| movieId                | The id of the movie showing for this schedule.                 | true     | Integer |
| cinemaId               | The id of the cinema used for this schedule.                   | true     | Integer |
| startDateTime          | The starting screening date and time.                          | true     | Date    |
| endDateTime            | The ending screening date and time.                            | true     | Date    |

* #### Response
HTTP Status: `200 OK`

Body: 
```json
{
  "id": 1,
  "movieId": 4,
  "cinemaId": 5,
  "startDateTime": "2017-02-01 10:00 +0800",
  "endDateTime": "2017-02-28 00:00 +0800"
}
```
| name                   | description                                                     |
|------------------------|-----------------------------------------------------------------|
| id                     | The id of the cinema.                                           |
| movieId                | The id of the movie showing for this schedule.                  |
| cinemaId               | The id of the cinema used for this schedule.                    |
| startDateTime          | The starting screening date and time.                           |
| endDateTime            | The ending screening date and time.                             |

### Delete Schedule
* #### Request
POST: `/api/v1/schedule/{scheduleId}`

Params: 

Body:
-none-

* #### Response
HTTP Status: `204 NO CONTENT`

Body: 
-none-



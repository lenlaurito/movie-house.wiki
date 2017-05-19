# Movie House Wiki
## Table of Contents
- **[Movie](#movie)**
  - [View all Movies](#view-all-movies)
  - [View Movie](#view-movie)
  - [Create Movie](#create-movie)
  - [Update Movie](#update-movie)
  - [Delete Movie](#delete-movie)
  - [Movie Request Body](#movie-request-body)
  - [Movie Response Body](#movie-response-body)
- **[Cinema](#cinema)**
  - [View all Cinemas](#view-all-cinemas)
  - [View Cinema](#view-cinema)
  - [Create Cinema](#create-cinema)
  - [Update Cinema](#update-cinema)
  - [Delete Cinema](#delete-cinema)
  - [Cinema Request Body](#cinema-request-body)
  - [Cinema Response Body](#cinema-response-body)
- **[Schedule](#schedule)**
  - [View all Schedules](#view-all-schedules)
  - [View Schedule](#view-schedule)
  - [Create Schedule](#create-schedule)
  - [Update Schedule](#update-schedule)
  - [Delete Schedule](#delete-schedule)
  - [Schedule Request Body](#schedule-request-body)
  - [Schedule Response Body](#schedule-response-body)

### Movie

#### View all Movies
##### Request
GET: `/api/v1/movie`

| Filter |   Type   |Required   | Description |Possible Values   |
|----------------|----------------|--------------|--------------|--------------|
| name           | String           | Optional   | Return only list of movies with the containing `name` | |
| genre          | String           | Optional   | Return only list of movies with the given `genre` |<ul><li>`ACTION`</li><li>`ADVENTURE`</li><li>`COMEDY`</li><li>`HORROR`</li><li>`SCIENCE_FICTION`</li></ul> |
| offset         | Integer           | Optional   | Required with `max`, return list of movies starting with `offset` | |
| max            | Integer           | Optional   | Required with `offset`, return `max` list of movies  | |


##### Response
HTTP Status: `200 OK`

Response Body: [Movie Response Body](#movie-response-body)

#### View Movie
##### Request
GET: `/api/v1/movie/{movieId}`

#### Response
HTTP Status: `200 OK`

Response Body: [Movie Response Body](#movie-response-body)

#### Create Movie
##### Request
POST: `/api/v1/movie`

Request Body: [Movie Request Body](#movie-request-body)

#### Response
HTTP Status: `201 CREATED`

Response Body: [Movie Response Body](#movie-response-body)

#### Update Movie
##### Request
PUT: `/api/v1/movie/{movieId}`

Request Body: [Movie Request Body](#movie-request-body)

#### Response
HTTP Status: `200 OK`

Response Body: [Movie Response Body](#movie-response-body)

#### Delete Movie
##### Request
DELETE : `/api/v1/movie/{movieId}`

#### Response
HTTP Status: `204 NO CONTENT`

###### Movie Request Body
```json
{
    "name": "Guardians of the Galaxy Vol. 2",
    "genre": "SCIENCE_FICTION",
    "duration": 136,
    "description": "Peter Quill and his fellow Guardians are hired by a powerful alien race, the Sovereign, to protect their precious batteries from invaders."
}
```
###### Permissible Fields

| Element/ Attribute           | Description                                   | POST       | Type   |Possible Values   |
|----------------|-----------------------------------------------|----------------|--------|--------|
| name           | The `name` of the movie.                        |  Required          | String |    |
| genre          | The `genre` of the movie.                      |  Required          | String | <ul><li>`ACTION`</li><li>`ADVENTURE`</li><li>`COMEDY`</li><li>`HORROR`</li><li>`SCIENCE_FICTION`</li></ul>   |
| duration       | The `duration` of the movie in *minutes*.                    |  Required          | Integer|    |
| description    | The `description` of the movie.                 |  Optional         | String |    |


###### Movie Response Body
```json
{
    "id": 10,
    "name": "Guardians of the Galaxy Vol. 2",
    "genre": "SCIENCE_FICTION",
    "duration": 136,
    "description": "Peter Quill and his fellow Guardians are hired by a powerful alien race, the Sovereign, to protect their precious batteries from invaders."
}
```



### Cinema

#### View all Cinemas
##### Request
GET: `/api/v1/cinema`

#### Params
| Filter |   Type   |Required   | Description |
|----------------|----------------|--------------|--------------|
| type          | String           | Optional   | Return only list of cinemas with the specific `type` |

##### Response
HTTP Status: `200 OK`

Response Body: [Cinema Response Body](#cinema-response-body)

#### View Cinema
##### Request
GET: `/api/v1/cinema/{cinemaId}`

#### Response
HTTP Status: `200 OK`

Response Body: [Cinema Response Body](#cinema-response-body)

#### Create Cinema
##### Request
POST: `/api/v1/cinema`

Request Body: [Cinema Request Body](#cinema-request-body)

#### Response
HTTP Status: `201 CREATED`

Response Body: [Cinema Response Body](#cinema-response-body)

#### Update Cinema
##### Request
PUT: `/api/v1/cinema/{cinemaId}`

Request Body: [Cinema Request Body](#cinema-request-body)

#### Response
HTTP Status: `200 OK`

Response Body: [Cinema Response Body](#cinema-response-body)

#### Delete Cinema
##### Request
DELETE : `/api/v1/cinema/{cinemaId}`

#### Response
HTTP Status: `204 NO CONTENT`

###### Cinema Request Body
```json
{
  "name": "2D Theater",
  "type": "STANDARD"
}
```

###### Permissible Fields

| Element/ Attribute           | Description                                   | POST       | Type   |Possible Values   |
|----------------|-----------------------------------------------|----------------|--------|--------|
| name           | The `name` of cinema.                        |  Required          | String | |
| type          | The `type` of cinema.  |  Required          | String |<ul><li>`IMAX`</li><li>`SPECIAL`</li><li>`STANDARD`</li></ul> |


###### Cinema Response Body
```json
{
  "id": 3,
  "name": "2D Theater",
  "type": "STANDARD"
}
```



### Schedule

#### View all Schedules
##### Request
GET: `/api/v1/schedule`

#### Params
| Filter |   Type   |Required   | Description |
|----------------|----------------|--------------|--------------|
| date           | Date           | (Optional)   | Return only list of movie schedules within the given `date`. <br />Date format should be `yyyy-MM-dd` |
| movieId          | Integer           | (Optional)   | Return only the schedules for the specific `movieId` |
| offset         | Integer           | (Optional)   | Required with `max`, return list of movies starting with `offset` |
| max            | Integer           | (Optional)   | Required with `offset`, return `max` list of movies  |


##### Response
HTTP Status: `200 OK`

Response Body: [Schedule Response Body](#schedule-response-body)

#### View Schedule
##### Request
GET: `/api/v1/schedule/{scheduleId}`

#### Response
HTTP Status: `200 OK`

Response Body: [Schedule Response Body](#schedule-response-body)

#### Create Schedule
##### Request
POST: `/api/v1/schedule`

Request Body: [Schedule Request Body](#schedule-request-body)

#### Response
HTTP Status: `201 CREATED`

Response Body: [Schedule Response Body](#schedule-response-body)

#### Update Schedule
##### Request
PUT: `/api/v1/schedule/{scheduleId}`

Request Body: [Schedule Request Body](#schedule-request-body)

#### Response
HTTP Status: `200 OK`

Response Body: [Schedule Response Body](#schedule-response-body)

#### Delete Schedule
##### Request
DELETE : `/api/v1/schedule/{scheduleId}`

#### Response
HTTP Status: `204 NO CONTENT`

###### Schedule Request Body
```json
{
    "movieId": 8,
    "cinemaId": 5,
    "startDateTime": "2017-05-12 17:00:00",
    "endDateTime": "2017-05-12 20:30:00"
}
```

###### Permissible Fields

| Element/ Attribute           | Description                                   | POST       | Type   |
|----------------|-----------------------------------------------|----------------|--------|
| movieId           | The `movieId` of the movie.                        |  Required          | Integer |
| cinemaId          | The `cinemaId` of the cinema.                      |  Required          | Integer | |
| startDateTime       | The scheduled start of screening time of the movie represented in `startDateTime` (24-hour format). <br />Date format is limited to `yyyy-MM-dd HH:mm:ss` (24-hour format)                    |  Required          | Date|
| endDateTime    | The scheduled end of screening time of the movie represented in `endDateTime` (24-hour format). <br />Date format is limited to `yyyy-MM-dd HH:mm:ss`                |  Required         | Date |


###### Schedule Response Body
```json
{
    "id": 40,
    "movieId": 8,
    "cinemaId": 5,
    "startDateTime": "2017-05-12 17:00:00",
    "endDateTime": "2017-05-12 18:30:00"
}
```

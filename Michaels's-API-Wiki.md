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

#### Params
| Parameter name |   Required   |
|----------------|--------------|
| page           | (Optional)   |
| size           | (Optional)   |
| genre          | (Optional)   |
| name           | (Optional)   |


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
  "name": "The Matrix",
  "genre": "action",
  "duration": 120,
  "description": "Sample description"
}
```
###### Movie Response Body
```json
{
  "id": 1,
  "name": "The Matrix",
  "genre": "action",
  "duration": 120,
  "description": "Sample description"
}
```

| name           | description                                   | required       | type   |
|----------------|-----------------------------------------------|----------------|--------|
| id             | The id of the movie.                          | auto-generated | Long   |
| name           | The name of the movie.                        |  true          | String |
| genre          | The genre of the movie.                       |  true          | String |
| duration       | The duration of the movie.                    |  true          | Integer|
| description    | The description of the movie.                 |  false         | String |


### Cinema

#### View all Cinemas
##### Request
GET: `/api/v1/cinema`

#### Params
| Parameter name |   Required   |
|----------------|--------------|
| page           | (Optional)   |
| size           | (Optional)   |
| type           | (Optional)   |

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
  "name": "Cinema A",
  "type": "Regular"
}
```
###### Cinema Response Body
```json
{
  "id": 2,
  "name": "Cinema A",
  "type": "Regular"
}
```

| name           | description                                   | required       | type   |
|----------------|-----------------------------------------------|----------------|--------|
| id             | The id of the cinema.                         | auto-generated | Long   |
| name           | The name of the cinema.                       |  true          | String |
| type           | The type of the cinema.                       |  true          | String |


### Schedule

#### View all Schedules
##### Request
GET: `/api/v1/schedule`

#### Params
| Parameter name |   Required   |
|----------------|--------------|
| page           | (Optional)   |
| size           | (Optional)   |
| date           | (Optional)   |
| movieName      | (Optional)   |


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
  "startDateTime": "2017-02-01 00:00:00",
  "endDateTime": "2017-02-28 00:00:00",
  "movie": {
    "id": 50,
    "name": "The Matrix",
    "genre": "action",
    "duration": 120,
    "description": "Part 1"
   },
  "cinema": {
    "id": 52,
    "name": "Cinema B",
    "type": "reg"
  }
}
```
###### Schedule Response Body
```json
{
  "id": 1,
  "startDateTime": "2017-02-01 00:00:00",
  "endDateTime": "2017-02-28 00:00:00",
  "movie": {
    "id": 50,
    "name": "The Matrix",
    "genre": "action",
    "duration": 120,
    "description": "Part 1"
   },
  "cinema": {
    "id": 52,
    "name": "Cinema B",
    "type": "reg"
  }
}
```

| name           | description                                   | required       | type   |
|----------------|-----------------------------------------------|----------------|--------|
| id             | The id of the schedule.                       | auto-generated | Long   |
| movie          | The movie.                                    |  true          | Movie  |
| cinema         | The cinema.                                   |  true          | Cinema |
| startDateTime  | The start time of the schedule.               |  true          | Date   |
| endDateTime    | The end time of the schedule.                 |  true          | Date   |


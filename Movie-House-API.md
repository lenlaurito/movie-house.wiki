# Functionalities
* [Add Movie](#add-movie)
* [Update Movie](#update-movie)
* [Delete Movie](#delete-movie)
* Show Movies
   * [No Filter](#show-movies)
   * [Filter by Genre](#show-movies-by-genre)
   * [Filter by Name](#show-movies-by-name)
   * [Filter by Genre and Name](#show-movies-by-genre-and-name)
* [Add Movie Schedule](#add-movie-schedule)
* [Update Movie Schedule](#update-movie-schedule)
* [Delete Movie Schedule](#delete-movie-schedule)
* Show Movie Schedules
   * [No Filter](#show-movie-schedules)
   * [Filter by Movie](#show-movie-schedules-by-movie)
   * [Filter by Date](#show-movie-schedules-by-day)

### Add Movie

Request: 

`POST /api/v1/movie`

Status Code: 201

Response Body: [Movie Response](#movie-response)

Sample Response Body:

```json
{
    "id": 1,
    "name": "The Invisible Guest",
    "genre": "Psychological",
    "duration": "1:45:00",
    "description": "sehgerhnjlgsndfjk"
} 
```

### Update Movie

Request:

`PUT /api/v1/movie/{id}`

Sample Request:

`PUT /api/v1/movie/1`

Status Code: 200

Response Body: [Movie Response](#movie-response)

Sample Response Body:

```json
{
    "id": 1,
    "name": "The Invisible Guest",
    "genre": "Psychological",
    "duration": "1:45:00",
    "description": "updated movie"
} 
```

### Delete Movie

Request:

`DELETE /api/v1/movie/{id}`

Sample Request:

`DELETE /api/v1/movie/1`

Status Code: 204

Response Body: None

### Show Movies

Request:

`GET /api/v1/movie`

Parameters: None

Status Code: 200

Sample Response Body:

```json
[
    {
        "id": 1,
        "name": "The Invisible Guest",
        "genre": "Psychological",
        "duration": "1:45:00",
        "description": "sehgerhnjlgsndfjk"
    },
    {
        "id": 2,
        "name": "Avengers: Infinity War",
        "genre": "Action, Fantasy",
        "duration": "2:30:00",
        "description": "sjdghvfhjabsfhbashf"
    }
]
```

### Show Movies by Genre

Request:

`GET /api/v1/movie/{genre}`

Parameters:

| Field       | Description                  | Required            | 
| ----------- |:---------------------------: | ------------------- |
| genre       | Genre of the movie           | true                |
| offset      | Starting point of pagination | false (default: 1)  |
| max         | Maximum number of offset     | false (default: 10) |

Status Code: 200

Sample Request:

`GET /api/v1/movie/genre=Psychological&offset=1&max=2`

Sample Response Body:

```json
[
    {
        "id": 1,
        "name": "The Invisible Guest",
        "genre": "Psychological",
        "duration": "1:45:00",
        "description": "sehgerhnjlgsndfjk"
    },
    {
        "id": 2,
        "name": "Se7en",
        "genre": "Psychological",
        "duration": "1:50:00",
        "description": "sjdghvfhjabsfhbashf"
    }
]
```

### Show Movies by Name

Request:

`GET /api/v1/movie/{name}`

Parameters:

| Field       | Description                  | Required            | 
| ----------- |:---------------------------: | ------------------- |
| name        | Genre of the movie           | true                |
| offset      | Starting point of pagination | false (default: 1)  |
| max         | Maximum number of offset     | false (default: 10) |

Status Code: 200

Sample Request:

`GET /api/v1/movie/name=Die Hard&offset=1&max=2`

Sample Response Body:

```json
[
    {
        "id": 1,
        "name": "Die Hard",
        "genre": "Action",
        "duration": "1:45:00",
        "description": "sehgerhnjlgsndfjk"
    },
    {
        "id": 2,
        "name": "Die Hard 2",
        "genre": "Psychological",
        "duration": "1:50:00",
        "description": "sjdghvfhjabsfhbashf"
    }
]
```

### Show Movies by Genre and Name

Request:

`GET /api/v1/movie/{genre}&{name}`

Parameters:

| Field       | Description                  | Required            | 
| ----------- |:---------------------------: | ------------------- |
| genre       | Genre of the movie           | true                |
| name        | Name of the movie            | true                |
| offset      | Starting point of pagination | false (default: 1)  |
| max         | Maximum number of offset     | false (default: 10) |

Status Code: 200

Sample Request:

`GET /api/v1/movie/genre=Action&name=Die Hard&offset=1&max=2`

Sample Response Body:

```json
[
    {
        "id": 1,
        "name": "Die Hard",
        "genre": "Action",
        "duration": "1:45:00",
        "description": "sehgerhnjlgsndfjk"
    },
    {
        "id": 2,
        "name": "Die Hard 2",
        "genre": "Action",
        "duration": "1:50:00",
        "description": "sjdghvfhjabsfhbashf"
    }
]
```

### Add Movie Schedule

Request: 

`POST /api/v1/movie-schedule`

Status Code: 201

Response Body: [Movie Schedule Response](#movie-schedule-response)

Sample Response Body:

```json
{
    "movieId": 1,
    "startDateTime": "01/25/2019",
    "endDateTime": "02/01/2019"
} 
```

### Update Movie Schedule

Request:

`PUT /api/v1/movie-schedule/{movieId}`

Sample Request:

`PUT /api/v1/movie-schedule/1`

Status Code: 200

Response Body: [Movie Response](#movie-schedule-response)

```

Sample Response Body:

```json
{
    "movieId": 1,
    "startDateTime": "01/25/2019",
    "endDateTime": "02/08/2019"
} 
```

### Delete Movie Schedule

Request:

`DELETE /api/v1/movie-schedule/{movieId}`

Sample Request:

`DELETE /api/v1/movie-schedule/1`

Status Code: 204

Response Body: None

### Show Movie Schedules

Request:

`GET /api/v1/movie`

Parameters: None

Status Code: 200

Sample Response Body:

```json
[
    {
        "movieId": 1,
        "startDateTime": "01/25/2019",
        "endDateTime": "02/08/2019"
    },
    {
       "movieId": 2,
       "startDateTime": "02/09/2019",
       "endDateTime": "02/16/2019"
    }
]
```

### Show Movie Schedules by Movie

Request:

`GET /api/v1/movie-schedule/{movieId}`

Parameters:

| Field       | Description                  | Required            | 
| ----------- |:---------------------------: | ------------------- |
| movieId     | id of the movie schedule     | true                |
| offset      | Starting point of pagination | false (default: 1)  |
| max         | Maximum number of offset     | false (default: 10) |

Status Code: 200

Sample Request:

`GET /api/v1/movie-schedule/movieId=1&offset=1&max=2`

Sample Response Body:

```json
[
    {
        "movieId": 1,
        "startDateTime": "01/25/2019",
        "endDateTime": "02/08/2019"
    },
    {
        "movieId": 1,
        "startDateTime": "01/25/2019",
        "endDateTime": "02/08/2019"
    }
]
```

### Show Movie Schedules by Day

Request:

`GET /api/v1/movie-schedule/{startDateTime}`

Parameters:

| Field         | Description                  | Required            | 
| ------------- |:---------------------------: | ------------------- |
| startDateTime | Date of Movie Schedule       | true                |
| offset        | Starting point of pagination | false (default: 1)  |
| max           | Maximum number of offset     | false (default: 10) |

Status Code: 200

Sample Request:

`GET /api/v1/movie-schedule/startDateTime=01252019&offset=1&max=2`

Sample Response Body:

```json
[
    {
        "movieId": 1,
        "startDateTime": "01/25/2019 ",
        "endDateTime": "02/08/2019"
    },
    {
        "movieId": 2,
        "startDateTime": "01/25/2019",
        "endDateTime": "02/01/2019"
    }
]
```

### Movie Response

| Field       | Description              |
| ----------- |:------------------------:|
| name        | Name of the movie        |
| genre       | Genre of the movie       |
| duration    | Duration of the movie    |
| description | Description of the movie |

### Movie Schedule Response

| Field         | Description                               |  
| ------------- |:-----------------------------------------:|
| movieId       | ID of the movie                           |
| startDateTime | Date when movie will be played            |
| endDateTime   | Date when movie will stop being played    |

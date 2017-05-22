# Movie House Wiki
## Table of Contents
- [Cinema](#cinema)
  - [View Cinema](#view-cinema)
  - [View All Cinema](#view-all-cinema)
  - [Create Cinema](#-cinema)
  - [Update Cinema](#update-cinema)
  - [Delete Cinema](#delete-cinema)
- [Movie](#movie)
  - [View Movie](#view-movie)
  - [View All Movie](#view-all-movie)
  - [Create Movie](#create-movie)
  - [Update Movie](#update-movie)
  - [Delete Movie](#delete-movie)
- [Schedule](#schedule)
  - [View Schedule](#view-schedule)
  - [View All Schedule](#view-all-schedule)
  - [Create Schedule](#create-schedule)
  - [Update Schedule](#update-schedule)
  - [Delete Schedule](#delete-schedule)


### Cinema

- #### View Cinema
   - ##### Request = GET: `/api/v1/cinema/{cinemaId}`
   - ##### Response = HTTP Status: `200 OK`
   - ##### Response Body = [Cinema Response Body](#cinema-response-body)
- #### View All Cinema
   - ##### Request = GET: `/api/v1/cinema`
   - ##### Response = HTTP Status: `200 OK`
   - ##### Response Body = [Cinema Response Body](#cinema-response-body)
   - ##### Parameters = [Cinema Parameter List](#cinema-parameter-list)
- #### Create Cinema
   - ##### Request = POST: `/api/v1/cinema`
   - ##### Request Body = [Cinema Request Body](#cinema-request-body)
   - ##### Response = HTTP Status: `201 CREATED`
   - ##### Response Body = [Cinema Response Body](#cinema-response-body)
- #### Update Cinema
   - ##### Request = PUT: `/api/v1/cinema/{cinemaId}`
   - ##### Request Body = [Cinema Request Body](#cinema-request-body)
   - ##### Response = HTTP Status: `200 OK`
   - ##### Response Body = [Cinema Response Body](#cinema-response-body)
- #### Delete Cinema
   - ##### Request = DELETE: `/api/v1/cinema/{cinemaId}`
   - ##### Response = HTTP Status: `204 NO_CONTENT`

##### Request
###### Cinema Request Body
```json
{
  "name": "Cinema Name",
  "type": "STANDARD"
}
```
##### Response
###### Cinema Response Body
```json
{
  "id": 1,
  "name": "Cinema Name",
  "type": "STANDARD"
}
```
##### Cinema Field Values
| name       | description         | required | type        |
|------------|---------------------|----------|------------ |
| id       | id of the Cinema  | generated     | Long      |
| name       | Name of the Cinema  | true     | String      |
| type       | Type of the cinema  | true     | Cinema.TYPE |

##### Cinema Parameter List (All Optional)
| name       | values         |description|
|------------|----------------|---------------|
| type| STANDARD, IMAX |Returns all Cinemas with the specified type|




### Movie

- #### View Movie
   - ##### Request = GET: `/api/v1/movie/{movieId}`
   - ##### Response = HTTP Status: `200 OK`
   - ##### Response Body = [Movie Response Body](#movie-response-body)
- #### View All Movie
   - ##### Request = GET: `/api/v1/movie`
   - ##### Response = HTTP Status: `200 OK`
   - ##### Response Body = [Movie Response Body](#movie-response-body)
   - ##### Parameters = [Movie Parameter List](#movie-parameter-list)
- #### Create Movie
   - ##### Request = POST: `/api/v1/movie`
   - ##### Request Body = [Movie Request Body](#movie-request-body)
   - ##### Response = HTTP Status: `201 CREATED`
   - ##### Response Body = [Movie Response Body](#movie-response-body)
- #### Update Movie
   - ##### Request = PUT: `/api/v1/movie/{movieId}`
   - ##### Request Body = [Movie Request Body](#movie-request-body)
   - ##### Response = HTTP Status: `200 OK`
   - ##### Response Body = [Movie Response Body](#movie-response-body)
- #### Delete Movie
   - ##### Request = DELETE: `/api/v1/movie/{movieId}`
   - ##### Response = HTTP Status: `204 NO_CONTENT`

##### Request
###### Movie Request Body
```json
{
  "name": "Movie Name",
  "genre": "COMEDY",
  "duration": 60,
  "description": "I am a description"
}
```
##### Response
###### Movie Response Body
```json
{
  "id": 1,
  "name": "Movie Name",
  "genre": "COMEDY",
  "duration": 60,
  "description": "I am a description"
}
```
##### Movie Field Values
| name       | description         | required | type        |
|------------|---------------------|----------|------------ |
| id       | Id of the Movie  | generated      | Long      |
| name       | Name of the Movie  | true      | String      |
| genre       | Genre of the Movie  | true     | Movie.GENRE |
| duration       | How long the Movie finishes (In Minutes)  | true     | Integer |
| description       | Description of the Movie  | false     | String |

##### Movie Parameter List (All Optional)
| name       | values         |description|
|------------|----------------|----------------|
| genre | ACTION, COMEDY, DRAMA, HORROR, SCIFI |Returns all Movies with the specified movie genre|
| offset| Integer |Required with max, returns paginated list of all Movies requested|
| max | Integer |Required with offset, returns paginated list of all Movies requested|


### Schedule

- #### View Schedule
   - ##### Request = GET: `/api/v1/schedule/{scheduleId}`
   - ##### Response = HTTP Status: `200 OK`
   - ##### Response Body = [Schedule Response Body](#schedule-response-body)
- #### View All Schedule
   - ##### Request = GET: `/api/v1/schedule`
   - ##### Response = HTTP Status: `200 OK`
   - ##### Response Body = [Schedule Response Body](#schedule-response-body)
   - ##### Parameters = [Schedule Parameter List](#schedule-parameter-list)
- #### Create Schedule
   - ##### Request = POST: `/api/v1/schedule`
   - ##### Request Body = [Schedule Request Body](#schedule-request-body)
   - ##### Response = HTTP Status: `201 CREATED`
   - ##### Response Body = [Schedule Response Body](#schedule-response-body)
- #### Update Schedule
   - ##### Request = PUT: `/api/v1/schedule/{scheduleId}`
   - ##### Request Body = [Schedule Request Body](#schedule-request-body)
   - ##### Response = HTTP Status: `200 OK`
   - ##### Response Body = [Schedule Response Body](#schedule-response-body)
- #### Delete Schedule
   - ##### Request = DELETE: `/api/v1/schedule/{scheduleId}`
   - ##### Response = HTTP Status: `204 NO_CONTENT`

##### Request
###### Schedule Request Body
```json
{
  "movie": {"id": 5},		
  "cinema": {"id": 1},
  "startDateTime": "2011-2-17 6:00 +0800",
  "endDateTime": "2011-2-17 7:00 +0800"
}
```
##### Response
###### Schedule Response Body
```json
{
  "id": 1,
  "movie": {
        "id": 5,
        "name": "Movie Name",
        "genre": "COMEDY",
        "duration": "60 min",
        "description": "I am a description"
  },		
  "cinema": {
        "id": 1,
        "name": "Cinema Name",
        "type": "STANDARD"
  },
  "startDateTime": "2011-2-17 6:00 +0800",
  "endDateTime": "2011-2-17 7:00 +0800"
}
```
##### Schedule Field Values
| name       | description         | required | type        |
|------------|---------------------|----------|------------ |
| id       | Id of the Schedule  | generated      | Long      |
| movie       | [Movie Values](#movie-field-values)  | true      | Movie      |
| cinema       | [Cinema Values](#cinema-field-values)  | true     | Cinema |
| startDateTime       | Date when the Schedule starts (yyyy-MM-dd HH-mm Z)  | true     | Date |
| endDateTime       | Date when the Schedule ends (yyyy-MM-dd HH-mm Z)  | true     | Date |

##### Schedule Parameter List
| name       | values         |description|
|------------|----------------|-------------|
| date | Date in yyyy-MM-dd format | Returns all Schedule with the specified date|
| movieId | [Movie Id Values](#movie-field-values) | Returns all Schedule with the specified movie id|
| offset| Integer |Required with max, returns paginated list of Schedule requested|
| max | Integer |Required with offset, returns paginated list of Schedule requested|
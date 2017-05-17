# Movie House Wiki
## Table of Contents
- [Cinema](#cinema)
  - View Cinema
  - View All Cinema
  - Create Cinema
  - Update Cinema
  - Delete Cinema
- [Movie](#movie)
  - View Movie
  - View All Movie
  - Create Movie
  - Update Movie
  - Delete Movie
- [Schedule](#schedule)
  - View Schedule
  - View All Schedule
  - Create Schedule
  - Update Schedule
  - Delete Schedule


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

##### Cinema Parameter List
| name       | values         |
|------------|----------------|
| type| STANDARD, IMAX |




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
  "genre": "Comedy",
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
  "genre": "Comedy",
  "duration": 60,
  "description": "I am a description"
}
```
##### Movie Field Values
| name       | description         | required | type        |
|------------|---------------------|----------|------------ |
| id       | id of the Movie  | generated      | Long      |
| name       | Name of the Movie  | true      | String      |
| genre       | Genre of the Movie  | true     | Movie.GENRE |
| duration       | How long the movie finishes (In Minutes)  | true     | Integer |
| description       | Description of the cinema  | false     | String |

##### Movie Parameter List
| name       | values         |
|------------|----------------|
| genre | ACTION, COMEDY, DRAMA, HORROR, SCIFI |
| offset| Integer |
| max | Integer |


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
  "startDateTime": "11/2/17 6:00 +0800",
  "endDateTime": "11/2/17 7:00 +0800"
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
        "genre": "Comedy",
        "duration": "60 min",
        "description": "I am a description"
  },		
  "cinema": {
        "id": 1,
        "name": "Cinema Name",
        "type": "STANDARD"
  },
  "startDateTime": "11/2/17 6:00 +0800",
  "endDateTime": "11/2/17 7:00 +0800"
}
```
##### Schedule Field Values
| name       | description         | required | type        |
|------------|---------------------|----------|------------ |
| id       | Id of the Schedule  | generated      | Long      |
| movie       | [Movie Values](#movie-field-values)  | true      | Movie      |
| cinema       | [Cinema Values](#cinema-field-values)  | true     | Cinema |
| startDateTime       | Date when the schedule starts (yyyy-MM-dd HH-mm Z)  | true     | String |
| endDateTime       | Date when the schedule ends (yyyy-MM-dd HH-mm Z)  | true     | String |

##### Schedule Parameter List
| name       | values         |
|------------|----------------|
| date | Dates in yyyy-MM-dd format |
| movieId | [Movie Id Values](#movie-field-values) |
| offset| Integer |
| max | Integer |
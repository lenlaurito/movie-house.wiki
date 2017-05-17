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

### Movie

#### View all Movies
##### Request
GET: `/api/v1/movie`

#### Params
| Parameter name |   Required   |
|----------------|--------------|
| page           | (Optional)   |
| size           | (Optional)   |
| name           | (Optional)   |
| genre          | (Optional)   |

#### Create Movie
##### Request
POST: `/api/v1/movie`

Request Body: [Movie Request Body](#movie-request-body)

#### Response
HTTP Status: `201 CREATED`

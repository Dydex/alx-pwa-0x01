## CineSeek - API Explorer (Movies Database App)

## Overview

The MoviesDatabase API (RapidAPI) provides access to a rich dataset of movies, TV shows, actors, and related information. It shows developers to search and retrieve detailed metadata about films, cast memebers, genres, releasee dates, and streaming availability. It is perfect for entertainment apps, dashboards or recommendation systems.

## Version

Api version: V1
Base URL: https://moviesdatabase.p.rapidapi.com

## Available Endpoints

| Endpoint                       | Method | Description                                                                          |
| ------------------------------ | ------ | ------------------------------------------------------------------------------------ |
| `/titles`                      | `GET`  | Retrieves a list of movie titles with optional filters (genres, release year, etc.). |
| `/titles/search/title/{title}` | `GET ` | Searches for a movie or TV show by its title.                                        |
| `/titles/{id}`                 | `GET ` | Fetches detailed information for a specific movie or show by ID.                     |
| `/titles/random`               | `GET`  | Returns a random movie or show from the database.                                    |
| `/actors `                     | `GET`  | Lists actors and their associated filmography.                                       |
| `/genres`                      | `GET ` | Retrieves all available genres.                                                      |
| `/tiles/series/{id}/episodes`  | `GET`  | Lists episodes for a given TV series ID.                                             |

## Request and Response Format

# Request Example

GET https://moviesdatabase.p.rapidapi.com/titles/search/title/inception
Headers:
"x-rapidapi-key": "YOUR_RAPIDAPI_KEY"
"x-rapidapi-host": "moviesdatabase.p.rapidapi.com"

# Response Example

{
"results": [
{
"id": "tt1375666",
"titleText": {
"text": "Inception"
},
"releaseYear": {
"year": 2010
},
"primaryImage": {
"url": "https://image.tmdb.org/t/p/original/inception.jpg"
}
}
]
}

## Authentication

All API requests must include authetication headers provided by RapidAPI. Reister on RapidAPI and subscribe to the MOviesDatabase API to obtain your key.

** Required Headers: **
| Header | Description|
|--------|------------|
| `x-rapidapi-key` | Your unique RapidAPI key |
| `x-rapidapi-host` | The host for the MoviesDatabase API (`moviesdatabase.p.rapidapi.com`) |
| `Content-Type` | (Optional) `Use application/json` for POST requests |

** Example in Javascript: **

const options = {
method: 'GET',
headers: {
'x-rapidapi-key': process.env.NEXT_PUBLIC_MOVIES_API_KEY,
'x-rapidapi-host': 'moviesdatabase.p.rapidapi.com'
}
};

const response = await fetch('https://moviesdatabase.p.rapidapi.com/titles/random', options);
const data = await response.json();
console.log(data);

## Error Handling

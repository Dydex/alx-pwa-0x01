## CineSeek - API Explorer (Movies Database App)

## Overview

The MoviesDatabase API (RapidAPI) provides access to a rich dataset of movies, TV shows, actors, and related information. It shows developers to search and retrieve detailed metadata about films, cast memebers, genres, releasee dates, and streaming availability. It is perfect for entertainment apps, dashboards or recommendation systems.

## Version

Api version: V1
Base URL: https://moviesdatabase.p.rapidapi.com

## Available Endpoints

| Endpoint                     | Method | Description                                                                          |
| ---------------------------- | ------ | ------------------------------------------------------------------------------------ |
| `/titles`                    | GET    | Retrieves a list of movie titles with optional filters (genres, release year, etc.). |
| /titles/search/title/{title} | GET    | Searches for a movie or TV show by its title.                                        |
| /titles/{id}                 | GET    | Fetches detailed information for a specific movie or show by ID.                     |
| /titles/random               | GET    | Returns a random movie or show from the database.                                    |
| /actors                      | GET    | Lists actors and their associated filmography.                                       |
| /genres                      | GET    | Retrieves all available genres.                                                      |
| /tiles/series/{id}/episodes  | GET    | Lists episodes for a given TV series ID.                                             |

## Request and Response Format

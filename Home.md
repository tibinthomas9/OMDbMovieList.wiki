# Overview: 
Displays a searchable list of movies based on an iput key using OMDb API


# Todo
 - Sort movie list data

# Tech Stack: Swift, SwiftUI

# Architecture: MVVM

# Deployment Target: iOS 15

# Model:

## Movie 

 Attributes:

 Poster: String,
 
 Title: String, 

 Year: String,

 imdbID: String,

 Type: String

## MovieSearchResponse

 Attributes:

 Search: [Movie],

 totalResults: String,

 Response: String


# NetworkLayer:

## HttpClient

 - fetchHttpData<T: Decodable>(from: URL, responseType: T.Type) async throws -> T?

## OMDbMovieSearchHttpService 

 - getMovieList(searchKey: String) -> MovieSearchResponse






# Screen: MovieList

## Fuctional Feature: 

List Movies
Search Movies based on key (default value = "Batman")


## Technical feature:

Pagination
Refresh
Loading Indicators
Error Handling
Tests

# ViewModel: MovieListViewModel

Data

- movies: [Movie]
- page: Int
- totalResults: Int?
- searchKey: String = "Batman"
- isMoreDataAvailable: Bool = True
- service: OMDbMovieSearchService
- state: LoadingState Enum(empty, loading, loaded, error)
- error: Error








Methods
 - getMovies async
 - loadMoreData 





Overview: Displays a searchable list of movies based on an iput key using OMDb API


Tech Stack: Swift, SwiftUI
Architecture: MVVM

# Model:

Movie 
 Attributes:
 Poster: String, 
 Title: String, 
 Year: String
 imdbID: String 
 Type: String

MovieSearchResponse
 Attributes:
 Search: [Movie]
 totalResults: String
 Response: String


# NetworKService:
OMDbMovieSearchHttpService 
 - getMovieList(searchKey: String) -> MovieSearchResponse

HttpClient
 - fetchHttpData<T: Decodable>(from: URL, responseType: T.Type) async throws -> T?




# Screen: MovieList

Fuctional Feature: 
List Movies
Search Movies based on key (default value = "Batman")


Technical feature:
Pagination
Refresh
Loading Indicators
Error Handling
Tests

# ViewModel
MovieListViewModel


 -getMovies





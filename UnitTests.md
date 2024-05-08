# MovieListViewModelTests

## - testMovieListSuccefulFetch

 given: key

 when: GetMoviesService

 then: Successful Response

## - testIsMoreDataAvailableSuccess

given: movies.count < totalItems

 when: get isMoreDataAvailable

 then: isMoreDataAvailable= true

## - testIsMoreDataAvailableFailure

given: movies.count >= totalItems

 when: get isMoreDataAvailable

 then: isMoreDataAvailable= false

## - testGetMoreData

 given: isMoreDataAvailable = true

 when: getMoreData

 then: Should fetch new results
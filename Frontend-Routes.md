# User-Facing Routes

***

## `/signUp` - 
* get - displays signup page
* post - submits signup form

## `/logIn` - 
* get - displays login page
* post - submits login form

## `/home`(protected) - 
* get - displays dashboard + portfolio + watchlist
* post - adds a new stock to the portfolio (buy)
* delete - deletes stock belonging to current user (sell)
* post - adds a new stock to the watchlist 
* delete - deletes stock belonging to current user from watchlist

## `/assets/:assetId` - 
* get - displays specific asset 


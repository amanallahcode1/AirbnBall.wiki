# API Routes

***

## This web app uses these API routes to create an application that is dynamic, efficient, and asynchronous for the user. 


***
## Watchlist
   * A logged in user may delete one of their own assets by removing it from the list of assets in their watchlist without doing a hard refresh.
     * This would be done asynchronously.
       * `DELETE /api/watchlist/stock/:id`

***
## Portfolio
    * A logged in user may delete one of their own assets by removing it from the list of assets in their portfolio without doing a hard refresh.
     * This would be done asynchronously.
       * `DELETE /api/portfolio/stock/:id`


***
## API PATHS

### Watchlist
  * `DELETE /api/watchlist/stock/:id`
  * `POST /api/watchlist/stock/:id`

### Portfolio
  * `DELETE /api/portfolio/stock/:id`
  * `POST /api/portfolio/stock/:id`

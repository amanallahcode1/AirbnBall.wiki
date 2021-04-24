# API Routes

***

## This web app uses these API routes to create an application that is dynamic, efficient, and asynchronous for the user. 


***
## spots (courts)
   * `GET /api/courts` - Shows all basketball courts (filtered by area)
   * `GET /api/court/:id` - Shows specific basketball court
   

***
## bookings
   * `GET /api/bookings` - Logged in users may view all their bookings
   * `GET /api/booking/:id` - Logged in users may view a specific booking
   * `POST /api/bookings` - Logged in users can create a new booking
   * `DELETE /api/bookings/:id` - Logged in users can deleted a specific booking

***
## reviews
   * `GET /api/court/:id/reviews` - Logged in users may view reviews of a specific court
   * `POST /api/court/:id/review` - Logged in users may post a review of a court
   * `PATCH /api/court/:id/review/:id` - Logged in users can edit one of their reviews
   * `DELETE /api/court/:id/review/:id` - Logged in users can delete a specific review



***

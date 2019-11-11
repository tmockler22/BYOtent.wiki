### HTML 
* `GET /` `StaticPagesController#root`

### API Endpoints
## `users`
* `GET /api/users/:user_id` - user's profile page
* `POST /api/users` -sign up

## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## `campsites`
* `GET /api/campsites` - returns campsites
* `GET /api/campsites/:id` - returns a campsite 
* `POST /api/campsites` - creates a campsite
* `PATCH /api/campsites/:id` - edits a campsite
* `DELETE /api/campsites/:id` - removes a campsite

## `bookings`
* `GET /api/bookings` - returns bookings
* `GET /api/bookings/:id` - returns a booking 
* `POST /api/campsites/:id/bookings` - creates a booking
* `PATCH /api/bookings/:id` - edits a booking
* `DELETE /api/bookings/:id` - removes a booking

## `reviews`
* `GET /api/reviews` - returns reviews
* `GET /api/reviews/:id` - returns a review
* `GET /api/campsites/campsite_id/reviews` - returns reviews for a specific campsite
* `POST /api/campsites/campsite_id/reviews` - creates a review 



 

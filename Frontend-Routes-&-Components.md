## Frontend Routes & Components


## Frontend Routes

### Accessible when logged out

* `/` - primary landing page
* `/restaurant/:restaurantId` - page of the associated restaurant with all of its information and components rendered except for the create reservation & review components
* `/login` - opens up login modal
* `/signup`- opens up sign up modal

### Accessible when logged in

* `/users/:userId` - presents user profile with a sidebar that allows the user to switch between a reservations tab, a saved restaurant tab, and an account tab. defaults to reservation tab
* `restaurant/restaurantId/reviews` - allows user to create a review on the associated restaurant
* `restaurant/restaurantId/reservation` - allows user to make a reservation at the associated restaurant
* `reviews/reviewId/edit` - allows current user to edit an existing review if their id matches that of the review's `user_id`
* `reservation/reservationId/edit` - allows current user to edit an existing reservation if their id matches that of the reservation's `user_id`


## Components Layout

### Main Page Layout

* `/` 
> * `LandingHeader`
> * `SearchReservation`
> * `RestaurantsIndex`
* `/restaurants/:restaurantId`
> * `RestaurantIndexItem`
> * `ReservationForm`
> * `ReviewsIndex`

### User's Profile and Sidebar

* `users/:userId`
> * `ProfileHeader`
> * `UserReservations`
> * `SavedRestaurants`
> * `AccountDetails`


## Modals

* `/login`
* `/signup`





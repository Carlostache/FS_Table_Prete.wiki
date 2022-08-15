## Backend Routes 

# HTML

* `GET /`-`StaticPagesController#root`


# API Endpoints


# **`users`**

* `POST /api/users` - signs up a new user and returns them to the landing page logged in
* `GET /api/users/:id` - brings user to their own reservations page with a sidebar that lets them access their saved restaurants and account details page
* `PATCH /api/users/:id/` - allows user to edit their profile details by filling out form on their account details tab pressing a "Save Changes" button

# **`session`**

* `POST /api/session` - logs user in to their profile and keeps them on the page they were on
* `DELETE /api/session` - logs current user out and either keeps them on page or returns them to landing page if they no longer have access

# **`restaurants`**

* `GET /api/restaurants` - returns a list of top recommended restaurants based on `params` of the current user's location if logged in. Return list of top restaurants if not logged in.
* `GET /api/restaurants/:id` - returns the page of the restaurant with respective menu, reviews, photos and a form for making reservations only if logged in.
* `GET /api/restaurants/search` - api route for taking in a query string and returning a list of restaurants that match the user's search form

# **`reservations`**

* `POST /api/restaurants/:restaurant_id/reservation` - allows logged in user to make a reservation at the associated restaurant
* `GET /api/reservations/:id` - brings logged in user to their reservation page that lists all their current reservations
* `PATCH /api/reservations/:id` - allows user to submit edited reservation information for a currently existing reservation
* `DELETE /api/reservations/:id` allows user to delete a reservation from their reservations page

# **`reviews`**

* `POST /api/restaurants/:restaurant_id/reviews` - allows logged in user to write a review for associated restaurant
* `GET /api/restaurants/:restaurant_id/reviews` - link to a longer list of reviews on a given restaurants page
* `PATCH /api/reviews/:id` - lets users submit an edited version of an existing review that will overwrite their old review
* `DELETE /api/reviews/:id` - lets user delete any review that they have created

# **`saved`**

* `POST /api/restaurants/:restaurant_id/saved` - creates a joins table association between the restaurant and the logged in user, marks the restaurant as saved on the user's profile
* `DELETE /api/restaurants/:restaurant_id/saved` - removes the saved restaurant from a logged in user's profile




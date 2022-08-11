## Backend Routes 

# HTML

* `GET /`-`StaticPagesController#root`


# API Endpoints


**`users`**

* `POST /api/users` - signs up a new user and returns them to the landing page logged in
* `GET /api/users/:id` - brings user to their own reservations page with a sidebar that lets them access their saved restaurants and account details page
* `PATCH /api/users/:id/` - allows user to edit their profile details by filling out form on their account details tab pressing a "Save Changes" button

**`session`**

* `POST /api/session` - logs user in to their profile and keeps them on the page they were on
* `DELETE /api/session` - logs current user out and either keeps them on page or returns them to landing page if they no longer have access

**`restaurants`**

*
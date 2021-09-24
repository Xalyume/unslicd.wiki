
This web app uses these following API routes in the Express backend and combines with React in the frontend to provide a single page app experience for the user.

# Sign Up
User can sign up using an email, username, and password.
* `POST /api/users` - Sign Up

# Log In
User can log in using either their email or username.
* `POST /api/session` - Log in User
* `DELETE /api/session` - Log out User
* `GET /api/session` - Check if user is logged in

# Pizza Slices
Users, once logged-in can create and edit/delete slices they've created.
* `GET /api/pizzaslices` - Get all of the slices that have been created.
* `POST /api/pizzaslices` - Create a new pizza slice.
* `PUT /api/pizzaslices/:id` - Edit a pizza slice that the user has created.
* `DELETE /api/pizzaslices/:id` - Delete a pizza slice that the user has created.

# Pizza Stores
Users, once logged-in can create and edit/delete stores they've created.
* `GET /api/stores` - Get all of the stores that have been created.
* `POST /api/stores` - Create a new store.
* `PUT /api/stores/:id `- Edit a store that the user has created.
* `DELETE /api/stores/:id` - Delete a store that the user has created.

# Check-Ins
Users, once logged-in can create and delete check-ins with the slice they had at which store.
* `GET /api/checkins` - Gets all of the logged in user's check-ins
* `POST /api/checkins` - Allows user to create a new check with a specific slice and store.
* `DELETE /api/checkins` - Allows user to delete their check-ins

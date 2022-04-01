## /
This page displays a sampling of random spots as well as a navigation bar with login/signup buttons. Each user-hosted spot has an update and delete button if it belongs to the currently logged in user. Logged in users will have a nav bar options to book a spot, host a spot, view their user profiles, or logout.
* `GET /`

***

## /login
This page displays a log in form
* `GET /login`
* `POST /login`

***

## /signup
This page displays a signup form
* `GET /signup`
* `POST /signup`

***

## /spots/:id
This page will display a particular LairBnB spot, as well as a navigation with login/signup buttons or logout buttons. If the logged in user owns the spot, this page also displays an update and delete button. Logged in users can view and interact with buttons on this page to book this spot, message the spot's host, or leave a review if they have booked this spot previously. The logged in owner of the spot can update or delete them.
* `GET /spots/:id`
* `POST /spots/:id/review/`
* `DELETE /questions/:id/`
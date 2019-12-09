### HTML
* `GET /` `StaticPagesController#root`

### API Endpoints
## users
* `GET /api/users/:user_id` - get users info
* `POST /api/users` -sign up

## session
* `POST /api/session` -log in
* `DELETE /api/session` -log out

## cafes
* `GET /api/cafes` -show all cafes
* `GET /api/cafes/:cafe_id` -show specific cafe
* `POST /api/cafes` -create a cafe
* `UPDATE /api/cafes/:cafe_id` -update cafe

## reviews
* `GET /api/cafes/:cafe_id/reviews` -get a cafe's reviews
* `POST /api/cafes/:cafe_id/reviews` -make a review for a cafe

## favorites
* `GET /api/users/:user_id/favorites` -get a user's favorite cafes
* `POST /api/users/:user_id/favorites` -make a cafe user's favorite
* `DELETE /api/users/:user_id/favorites` -remove a cafe from user's favorites

## reservations
* `GET /api/users/:user_id/reservations` -get a user's reservations
* `POST /api/users/:user_id/reservations` -make a reservation for this user
* `PATCH /api/users/:user_id/reservations/:reservation_id` -make changes to or cancel a reservation
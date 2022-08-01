Home
--
- ```GET /``` browse all Locations


Auth/Users
--
- ```GET /signup``` 
- ```POST /signup```
- ```GET /login```
- ```POST /login```

Locations
--
- ```GET /locations``` get all locations
- ```POST /locations/:id``` create a new location
- ```GET /locations/:id``` get a specific location
- ```PUT /locations/:id``` edit a location
- ```DELETE /locations/:id``` delete a location

Reviews
--
- ```POST /reviews/:locationId``` create review on location
- ```GET /reviews/:locationId``` get reviews for location
- ```PUT /reviews/:locationId/``` edit review for location
- ```DELETE /reviews/:locationId/``` delete review for location


Bookings
--
- ```POST /bookings``` create new booking
- ```GET /bookings/``` read bookings by user if user owns bookings
- ```DELETE /bookings/:userId/:locationId``` delete bookings


Favorites
--
- ```POST /favorite/:locationId``` create new booking
- ```GET /favorites/``` read favorites by user if user owns favorites
- ```DELETE /favorites/:userId/:locationId``` delete favorite

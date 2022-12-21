# Backend Routes

## HTML
- ```GET /``` - ```StaticPagesController#root```

## API Endpoints

### ```Users```
- ```GET /api/users/:id``` - view the user's page and favorite listings
- ```POST /api/users``` - sign up a user
- ```PATCH /api/users``` - update user's information

### ```Session```
- ```GET /api/session``` - restore session
- ```POST /api/session``` - log in
- ```DELETE /api/session``` - log out

### ```Listings```
- ```GET /api/listings``` - returns all listings; query params will help to fetch listings "for sale" and "for rent"
- ```GET /api/listings/:id``` - returns specific listing
- ```POST /api/listings``` - create a listing
- ```PATCH /api/listings/:id``` - edit a listing
- ```DELETE /api/listings/:id``` - remove a listing (change the status to "archive")

### ```Favorites```
- ```POST /api/favorites``` - mark a listing as favorite and add to 'favorites'
- ```DELETE /api/favorites/:id``` - uncheck mark from a listing and remove from 'favorites' page
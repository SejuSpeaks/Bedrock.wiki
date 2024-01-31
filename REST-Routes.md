## RESTful Routes

### Albums

- **GET /api/albums** - Retrieves all albums
- **POST /api/albums** - Creates an album for an artist
- **GET /api/albums/{id}** - Retreive an album by its id
- **PUT /api/albums/{id}** - Update an album
- **DELETE /api/albums/{id}** - Delete a specific resource by id

### Users

- GET /api/current

### Likes

- GET /api/current/likes
- GET /api/posts/{id}/likes
- POST /api/posts/{id}/likes
- DELETE /api/posts/{id}/likes

### Comments

- GET /api/current/comments
- GET /api/posts/{id}/comments
- POST /api/posts/{id}/comments
- DELETE /api/posts/{id}/likes

### Posts

- GET /api/{artistname}/posts
- POST /api/{artistname}/posts
- PUT /api/{artistname}/posts
- DELETE /api/{artistname}/posts
## RESTful Routes

### Albums

- **GET /api/albums** - Retrieves all albums
- **POST /api/albums** - Creates an album for an artist
- **GET /api/albums/{id}** - Retreive an album by its id
- **POST /api/albums/{id}** -Add song to an album
- **POST /api/albums/{id}/images** - Post image for an album
- **GET /api/albums/{tag}** - Retrieve albums by tag
- **PUT /api/albums/{id}** - Update an album
- **DELETE /api/albums/{id}** - Delete a specific resource by id

### Users

- GET /api/current

### Likes

- GET /api/likes/current - Gets Users likes
- GET /api/posts/{id}/likes - Gets the likes for a post
- POST /api/posts/{id}/likes - Likes a post
- DELETE /api/posts/{id}/likes -Deletes a like from a post

### Comments

- GET /api/posts/{id}/comments - Gets posts Comments
- POST /api/posts/{id}/comments - Posts a Comment on a Post
- PUT /api/posts/{id}/comments - Updates a Comment 
- DELETE /api/posts/{id}/comments- Deletes a comment on a Post

### Posts

- GET /api/posts/{community_id} - Gets all the posts for an Artists community
- POST /api/posts/{community_id}/{post_id}/images - Add Image to a Post
- POST /api/posts/{community_id} - Post a Post on the community
- PUT /api/posts/{community_id}/{post_id} - Update a Post
- DELETE /api/posts/{commuinty_id}/{post_id} - Delete a Post
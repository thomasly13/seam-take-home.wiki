# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `posts`
+ `GET /api/posts` - returns all blog posts
+ `GET /api/posts/{id}` - returns ID specific blog post
+ `POST /api/posts` - create a blog post
+ `PUT /api/posts/{id}` - update an existing blog post by its ID
+ `DELETE /api/posts/{id}` - delete a blog post by its ID

### `comments`
+ `GET /api/posts/{postId}/comments` - returns all comments for a ID specific blog post
+ `POST /api/posts/{postId}/comments` - create a new comment for a ID specific blog post

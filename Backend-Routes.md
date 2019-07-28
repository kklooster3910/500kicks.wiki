# Backend Routes

## HTML
  * GET / StaticPagesController#root - returns home page of "popular today" photos (based on personalized home feed)
## API Endpoints
### users
 * GET /api/users/:id - profile
 * POST /api/users - sign up
### session
 * POST /api/session - log in
 * DELETE /api/session - log out
### photographs
 * GET /api/photographs - returns popular photographs for that day
 * GET /api/photographs/:id - returns a selected photograph
 * POST /api/photgraphs - uploads a photograph to to public feed and profile
 * DELETE /api/photographs/:id - deletes a photo from profile, removes from public feed
### likes
 * POST /api/photographs/:photograph_id/likes - likes a photo
 * DELETE /api/photographs/:photograph_id/likes - unlike said photo
### comments
 * POST /api/photographs/:photograph_id/comments - creates a comment on a photo
 * DELETE /api/photographs/:photograph_id/comments - deletes comment on photo
### follows
 * GET /api/follows/:user_id - gets all follows for a user
 * POST /api/follows/:user_id - follows another user
 * DELETE /api/follows/:user_id - unfollows a user
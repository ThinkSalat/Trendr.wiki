# Routes
## Frontend Routes
* / (splash screen/main feed
* /user/:user_id
* /user/likes
* /user/collections
* /user/collection/:collection_id
* /user/:user_id/followers
* /user/:user_id/following
* /post/:post_id/:post_title

users - tumblr does subdomains -- username.tumblr.com. This may not work with heroku. The following will be used for development.

User profile/blog    /user/:user_id

Posts: /post/:post_id/:post_title
        alternatively /user/:user_id/post/:post_id

Searching: /search/:query (will search blogs, considering often-used tags in posts, likes, followers)


Main Feed : /  (if signed in)
Sign up/ Sign in: / (if no one signed in)


Followers: /user/:user_id/followers (user can make private)
Following: /user/:user_id/following (user can make private)

Likes: /user/likes

Collections: /user/collections (list of user collections with collection name, description, thumbnails and # posts)
Collection: /user/collection/:collection_id

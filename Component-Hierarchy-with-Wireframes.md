# Functional Component Hierarchy

* Root - wrap with Provider and hashRouter
    * App
        * Header - needs container for searchbar and navbar
            * Searchbar
            * Navbar
        * Main Content - needs container
            * Feed
                * New Post Bar - needs container
                    * New Post Bar Buttons
                * Avatars
                * Posts
                    * Post header
                    * Post Media
                    * Post description
                    * Post bottom nav - needs container for dispatching like, reblog and commentes
                        * notes - needs container for getting all notes on a post (could use include and send in with ajax req for post)
                        * comment
                        * reblog
                        * like
            * Sidebar
                * Sidebar Footer



# NavBar
* NavBar / SearchBar
    * Components:
        * Logo
        * Search Bar
        * Nav buttons
            * Home
            * messages
            * follows
            * activity
            * profile/settings
            * new post

# Main Feed
* App
    * Search / Nav
        * Search
        * Main Nav
    * Main Content
        * Profile Photos
          * on Hover: Profile Popover
        * Create Post Nav
          * text
          * photo
          * quote 
          * link
          * chat
          * audio
          * video
        * New Post Modal (Popup when from post nav)
          * post modal header
          * post form
          * post tags
          * form buttons
        * Main Content/Feed
          * avatar
          * post container
            * post header
            * post media
            * post author link
            * post description
            * post bottom nav
    * Sidebar
      * user list
      * other content
    * sidebar footer

***

![](https://raw.githubusercontent.com/ThinkSalat/Tumblr-Full-Stack-Clone/master/Documents/Wireframes%20Balsamiq/Main%20Feed.png)


# Sign in/ Sign up

* Sign in Sign/up
    * Search bar
    * Login Modal
    * Footer

***
 ![](https://raw.githubusercontent.com/ThinkSalat/Tumblr-Full-Stack-Clone/master/Documents/Wireframes%20Balsamiq/Session.png)

# Quick Compose Modal
* Quick Compose Nav
  * Quick Compose Nav Items

***

![](https://raw.githubusercontent.com/ThinkSalat/Tumblr-Full-Stack-Clone/master/Documents/Wireframes/quick%20compose%20modal.png)

# Create Post Modal

*Main Content
* Main Content
    * Modal goes over post nav, pushing down main content

***
![](https://raw.githubusercontent.com/ThinkSalat/Tumblr-Full-Stack-Clone/master/Documents/Wireframes/create%20post%20modal.png)

# Media Modal

***

![](https://raw.githubusercontent.com/ThinkSalat/Tumblr-Full-Stack-Clone/master/Documents/Wireframes/media%20modal.png)
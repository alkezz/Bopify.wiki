# User Stories

## Users

### Sign up

* As an unregistered User I would like to be able to sign up for an account on my website
  * On the signup page "/signup" I would like to be able to:
    * Use my email to sign up for an account, use a unique username to define who I am as a user, and upload a profile picture to use
    * After signing up I would prefer to be logged in automatically and sent to the landing page
  * If I enter invalid data I would like the website to:
    * Inform me as to what needs to be fixed to allow myself to sign up
    * Keep my data auto populated (barring password) so I can make the necessary fixes

### Log-in

* As a registered User I would like the ability to log in to my account using a form set up for me
  * On the login page:
    * I should have the ability to enter my email/username and password on a clearly laid out form to log in
    * The website should log me in on a successful request
  * If validation errors occur:
    * I would appreciate if the form can lay out what needs to be fixed
    * The form should stay populated (barring password) no matter the error to keep user experience fluid

### Demo User

* As a new user to the website, there should be sign up and log in buttons clearly situated on the website
  * The log-in and signup buttons should take you to the log-in page or the sign up page (respectively)
    * Once on one of these pages, there should be an option to log in as a guest user to experience the site without needing to sign up
      * Demo user should have all the functionality of a normal signed up user

### Log Out

* As a logged in user I should have the ability to log out of my account at any time via the nav bar
  * Logging out should be accessible no matter where you are while navigating the site
  * On log out you should be redirected to the landing page unless the page you're on can be accessed by unauthorized users

## Playlists

### Viewing Playlists

* As both a logged in and logged out user I should be able to see public playlists and be able to click into them to see the contents
  * As a logged in user when viewing playlists:
    * I should have the ability to listen to the playlist
    * I should have the ability to follow the playlist which will add it to my playlist list
    * I should have the ability to click into the user and see their profile
    * I should have the ability to like a song within the playlist
  * As a logged out user when viewing playlists:
    * I can see the contents of the playlist
    * I can not play any music or follow the playlist
    * I can click into the user profile and see their page

### Creating Playlists

* As a logged in user I should be able to create a playlist
  * When creating a playlist I should be able to give it a name, description, and a picture I can upload
  * After creating a playlist the option to add songs to the playlist should be there
  * I should also have the ability to remove songs from my playlist using a dedicated drop down
* As a logged out user I can not create playlists and when trying to will be redirected to the log in page

### Editing A Playlist

* As a logged in user when viewing playlists owned by me:
  * The option to edit my playlist should be available
    * When editing a playlist the form should auto populate the contents before hand
    * I should be able to edit the name, description, and picture of the playlist
* As a logged out user the option should never be available to me

### Deleting A Playlist

* As a logged in user when viewing playlists owned by me:
  * The option to delete a playlist should become available
  * You can only delete playlists owned by you
  * On successful delete playlist should not exist anymore but songs should still be in the data base
* As a logged out user the option to delete a playlist should never be available to me

## Albums

### Viewing Albums

* As both a logged in user and a logged out user I should have the ability to view an album like a playlist
  * As a logged in user I can play the album in order or play a certain song from the album
  * As a logged in user I can add songs in albums to playlists created by me or like them to add them to my liked songs folder
  * As a logged out user I should not have the ability to listen to music, add songs to a playlist, or like them

## Artists

### Viewing Artists

* As both a logged in and logged out user I should be able to view an artist's page
  * As a logged in user I should have the ability to play their music and see their albums
  * As a logged out user I can see artist albums and click into them but can not play any of their music

## Songs

### Viewing Songs

* Both logged in and logged out users should have the ability to view songs within playlists or albums
  * Only as a logged in user can I play the song
  * As a logged in user I should be able to like a song using a button and add it to a playlist owned by me using a drop down
  * As a logged out user I should not have the ability to listen to the song, like it, or add it to a playlist

## Followers

### Viewing Followers

* As a logged in user I should be able to view a list of people who are currently following me
* I should also be able to view a list of people who I currently follow as a logged in user
* As a logged out user the ability to follow and see followers should not be an option until you are logged in

### Following A User

* As a logged in user, the ability to follow a user should be available
  * Following a user should let me see their playlists on my home page
* Logged out users can not follow another user

### Unfollowing A User

* As a logged in user, I should be able to unfollow a user to remove them from my list of followers
  * Unfollowing a user will remove the ability to see their playlists on your homepage
* Logged out users can not use this feature


## Search Feature

### Querying A Search

* As both a logged in and logged out user I should be able to use the search bar to look for specific albums, songs, and playlists
* Both users can interact with the search results but certain functionalities like music playback and liking songs can only be used by a logged in user 
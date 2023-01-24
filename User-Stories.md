# Users

## Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and password and repeat password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can easily access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass
    * So that I can try again and correct them.

## Log in

* As a registered user, I want to be able to log in to the website via a log-in form with my valid credentials.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log in form.
      * So that I can easily access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass
      * So that I can try again with valid data.

## Demo User

* As an unregistered user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to demo the site without needing to sign up or log in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out

* As a logged in user, I want to log out via an easy to find log out button
  * While on any page of the site:
    * I can log out of my account and be redirected to the splash page
      * So that I can easily log out to keep my information secure

# Photos

## Viewing Photos

* As a user, I would like to be able to view all photos in the `/explore` page regardless of logged in status.
  * While on the `/explore` page, I can click photos that would redirect me to that photo's page. 
    * So that I can view the page and perform other actions as needed.

## Uploading Photos

* As a logged in user, I would like to upload photos to the site and have them displayed in the `/explore` page. 
  * when I am on the `/new-photo` page:
    * I can upload a photo with a name and an optional description.
      * So that I can share my pictures with others

## Editing Photos

* As a logged in user, I would like to edit photos that I uploaded to the site and have the changes be reflected in the `/explore` page. 
  * when I am on the `/photo/:photoId/edit` page:
    * I can edit the photo's name and description.
      * So that I can change the picture or information that I want to share with others.

## Deleting Photos

* As a logged in user, I would like to delete photos on the site and have them removed from the `/explore` page. 
  * when I am on the `/photo/:photoId/delete` page:
    * I can delete a photo and have the deletion persists.
      * So that I can remove my picture from the site.

# Albums 

## Viewing Photos

* As a logged in user, I would like to be able to view all photos in my `/albums` page.
  * While on the `/albums` page, I can click on a specific album that would redirect me to that `/albums/albumId` page. 
    * So that I can view the contents of the album.

## Creating Albums

* As a logged in user, I would like to create albums on the site and have them displayed in my `/albums` page. 
  * when I am on the `/albums` page:
    * I can create an album with a name and an optional description.
      * So that I can group my pictures with inside the album

## Editing Albums

* As a logged in user, I would like to edit albums that I uploaded to the site and have the changes be reflected in the `/albums` page. 
  * when I am on the `/albums/:albumId/edit` page:
    * I can edit the album's name and description.
      * So that I can change album information.

## Deleting Albums

* As a logged in user, I would like to delete albums on the site and have them removed from the `/albums` page. 
  * when I am on the `/albums/:albumId/delete` page:
    * I can delete an album and have the deletion persists.
      * So that I can remove albums from the site.





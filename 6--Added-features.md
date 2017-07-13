### Tags:
You can find post's tags in the bottom , when you click a tag, you will be redirected to a page like `/tag/foo` contains all posts related to that tag.
***
### Search:
When you search for a keyword, you will be redirected to `/search` route as you see results.
***
### Comments control system
In control panel, You will find `Comments` section below posts..

That contains recent comments added by users with only one option to delete them..

Logically, Admin's cannot edit other users' comments ..

I should implement editing own comments, but that will be done in the future.
***
### Views counter
That's a basic counter that depends on a method that update the `view` column of the given post..

That method will be called when a visitor opens a post.
***
### Author posts:
Every user has a custom URL to view his posts .. Navigating to `/author/name` will redirect you to that author's contributed posts.
***
### Other features:
- User's profile .. He can change his own name, email, photo and password.
- Added `User Bio` .. A few words about the user, He can change it in profile page.
- Added `About` and `contact-us` pages ... They are static for now .
- Added `Favicon` , that small icon next to page title in browser's tab 😄
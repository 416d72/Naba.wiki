### There were some logical problems But I've fixed them like below:
**1. Sequences:**
- When Admin deletes a category, It should automatically deletes its related posts.
- When Admin deletes a post, It should automatically deletes its related comments.
- When disabling a category, It's related posts shouldn't be displayed in front end.
- When disabling a user, his posts and comments shouldn't be displayed in front end.
- Any disabled user, category, post or advertisement will only be visible to admins in control panel.

**2. Dealing with uploaded images:**
- When uploading a new image for any purpose (post, user,ad ,.. etc) , The old image should be deleted first before uploading the new one (except default avatar images as they are not being deleted).

**3. Forms:**
- Converted from modal form to classic static form in Posts and ads sections, The reason is to implement a basic text editor, and date picker in easy way.

**4. Posts routes**
- Remade posts route from `/post/title/id` to this `/post/id`. Because any user could just change post's ID in address bar, that would result in displaying the new post based on its ID, but the old title would remain the same.

**5. 404 Page:**
- Made it more human readable , with a link embedded in a text and picture that will lead you to the page you came from.
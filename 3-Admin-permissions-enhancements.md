When I was about to finish that tutorial, I realised that the permissions system is very weak and needs some improvements.

- Any admin could delete the site owner account!

- The site owner and admins could easily change any account's password and private info !!

- Any admin could delete all User-groups including `Admins` , that would cause the registration and login system to fail, And even the super admin wouldn't be able to fix that unless getting into database and starting a full rebuilding the missed data manually.

**That was a disaster**, So I started to make it more sensible, but because the lack of spare time, I made it a small improvement.

**Super admin can do the following:**
- Editing Users groups permissions (Cannot delete Admins nor Users groups).
- Add a new users group and edit or delete them.
- Change his own private data (without status or user-group).
- Change other users' status and user-group only (Can't change their private data).
- Deleting any other user.

Of course, that should be put in mind when creating the database tables and the beginning of script , but like I wrote above, I didn't have enough time to recreate everything , You may take that in consideration and if you reached a solution , please do a `pull request` and I'll accept it if it was neat.

**Normal admins can do the following:**
- Change his own private data (without status or user-group).
- Change normal users' status (Can't change their private data)  except admins.
- Deleting other users except admins.

**Any admin can:**
- add/edit/delete posts, categories and ads.
- delete comments.
- Edit normal users status and delete them.
- Change site settings (These settings have small UI effects, In the future I'll tune them).

Normal users can only comment on articles 😆
***
Currently, the super admin's credentials are:
- Email : `akkk33@protonmail.com`
- Password: `123`

If you got an error , create a test.php file and `echo password_hash(123,1);` then copy the output to database manually.
When developing, it is useful to have a local database set up, for a variety of reasons.

Since savefiles no longer store character info, your character and preferences will reset between each startup. This can be problematic in adding a lot of time to the development and testing cycle. As such, it's useful to set one up. This is a guide on how to do so.

## Setup MariaDB (Windows)

Download and install [MariaDB Community Server](https://mariadb.com/downloads/mariadb-tx) for your operating system. Be sure to install the following components:

* Database Instance
* Client Programs
* HeidiSQL

![image](https://user-images.githubusercontent.com/10366817/226750032-4febda9e-c8d5-4740-8a38-970175d6342a.png)

Set a root password, something you will remember. It doesn't need to be properly secure, since you won't be storing anything or hosting it publicly. Do **not** enable remote access for root.

![image](https://user-images.githubusercontent.com/10366817/226750091-512dc750-715a-4e71-aad2-b9bbafe2603c.png)

Install it as a service, with networking enabled. The default settings are fine. This means it will run 24/7 in the background. You can manage this in the Windows Services viewer.

![image](https://user-images.githubusercontent.com/10366817/226750111-aeaeb54b-c537-4452-b0fe-a87dca9d5788.png)
![image](https://user-images.githubusercontent.com/10366817/226754520-26cba11d-e1fb-4852-b607-59d9940280b2.png)

Open HeidiSQL, Click on new to create a new session, check prompt for credentials and leave the rest as default.

![image](https://user-images.githubusercontent.com/10366817/226749653-c7062c10-9ec4-4fc2-af5f-a94a39cb6025.png)

Click save, then click open and enter in root for the username and the password you setup during the installation.

![image](https://user-images.githubusercontent.com/10366817/226750443-46a7daac-e366-4fbb-b359-4ad4ce261c09.png)

Right click on the server entry in the left side plane (the area with `information_schema`, `mysql`, etc) (the server entry will be the first one) and go to `Create new -> Database`

![image](https://user-images.githubusercontent.com/10366817/226750602-fb1b654f-f2b1-459e-9352-ff4bc421f43a.png)

You can name it anything at this step. The default config is `ss13beedb`, so go ahead and use that. Don't name it `test`, or you will have security issues.

![image](https://user-images.githubusercontent.com/10366817/226750893-30f99437-f057-4df0-abf5-7fdf6a058b24.png)

Select the database you just created and then go to `File -> Open SQL File` and open the file `beestation_schema.sql` file located at `SQL/beestation_schema.sql`. You can also find it [https://raw.githubusercontent.com/BeeStation/BeeStation-Hornet/master/SQL/beestation_schema.sql here], but it may be newer than the version you are using. If it asks you to auto-detect, hit Yes. Ignore any "access violation" errors, the import works anyway.

![image](https://user-images.githubusercontent.com/10366817/226751019-4fbfd2e7-4b28-4556-9aed-72f7250dfe35.png)
![image](https://user-images.githubusercontent.com/10366817/226751081-aebf3ee7-ad12-49a5-9813-b3b86633abc4.png)

Press the blue play icon in the topic bar of icon hieroglyphs and pray. If the schema imported correctly you should have no errors in the message box on the bottom.  

![image](https://user-images.githubusercontent.com/10366817/226751353-990f55ff-c517-470d-95c1-dad308f039bf.png)

Create a new user account for the server by going to `Tools -> User Manager`.

* **Username:** Anything, but `ss13dbuser` is the default
* **Password:** Any string of random text, you don't need to remember it, just paste it into your database config. You can randomly generate one by pressing the arrow on the password field. Be sure to copy it.
* **From host:** `127.0.0.1`
* **Permissions:** Press "Add object", select the database you created. Under the new object, add:
   * `SELECT`
   * `DELETE`
   * `INSERT`
   * `UPDATE`

![image](https://user-images.githubusercontent.com/10366817/226752488-c42c8c72-cff6-40fa-9b70-ce86165f1b79.png)

## Update dbconfig

Now, on your local copy of the repository, open [config/dbconfig.txt](https://github.com/BeeStation/BeeStation-Hornet/blob/master/config/dbconfig.txt) in a text editor.

Set the following:

* Uncomment `SQL_ENABLED` by removing the `#` in front of it.
* `ADDRESS 127.0.0.1`
* `PORT 3306`
* `FEEDBACK_DATABASE ss13beedb` (or whatever you set)
* `FEEDBACK_LOGIN ss13dbuser` (or whatever you set)
* `FEEDBACK_PASSWORD password` (replace with the password you set for the created user)

![image](https://user-images.githubusercontent.com/10366817/226753652-b21d1575-5ea0-4135-9961-0488643caafc.png)

## Skip Worktree

Now, on git, this will create tracked changes that you don't want to commit to any future PRs. So you need to tell git to not process any changes in the file. If you use git command line, this is trivial.

Run `git update-index --skip-worktree config/dbconfig.txt`. Git will now ignore changes to this file locally. If you wish to undo this at any point, run `git update-index --no-skip-worktree config/dbconfig.txt`.

![image](https://user-images.githubusercontent.com/10366817/226753880-87e34e53-5cf1-4f33-bab5-3057d81dc127.png)

If you do not use command line, you should still be able to accomplish this somehow, google the equivalent for whatever tool you use.

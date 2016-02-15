# Basic Install Guide
How to install the Rifka Database Application.

## Windows
1. For easiest installation on a Windows Machine install WAMP Server:  
Available on the [WAMP Server Website](http://www.wampserver.com/en/)  

2. Open the command prompt and navigate to your www directory, e.g:  
`cd c:/wamp/www`

3. Clone the Rifka Github repository (Assuming you already have [git installed](https://git-scm.com/download/win)):  
`git clone https://github.com/danielhookins/rifka.git`

4. Download and Install Composer for Windows:  
Available on the [Composer Website](https://getcomposer.org/download/)

5. Change to the rifka directory  
`cd rifka`

6. Use composer to install required packages  
`composer install`

7. Rename the .env.example file to .env and then run the key generator:  
`cp .env.example .env`  
`php artisan key:generate`  

8. Create a new MySQL database  
`mysql -u root -p`  
`create database rifka;`  
`exit`  

9. Edit the .env file to match your local environment and default settings  
In particular set-up your database:

  ```
  DB_HOST=localhost
  DB_DATABASE=rifka
  DB_USERNAME=root
  DB_PASSWORD=password
  DB_DB_BACKUP_PATH=C:/dropbox/db_backups/
  ``` 
  Also be sure to set up your default user.  You will need this to manage new users.  
  ```
  DEFAULT_USER_NAME=admin
  DEFAULT_USER_EMAIL=admin@org.co.id
  DEFAULT_USER_PASSWORD=password123
  ```  

10. Migrate and seed the database  
`php artisan migrate --seed`

11. Rename the logo.example.png file.  You can replace this with your organisation's logo later.  
`mv public/images/logo.example.png public/images/logo.png`  

12. Point your web browser you your install location and log in using the default user settings. E.g.:  
`http://localhost/rifka/public/`  
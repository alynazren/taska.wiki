How to setup : 
1) **git clone https://github.com/alynazren/taska.git**

2) cd into project folder, and run **composer update** . This will download 'vendor' folder into the application

3) create empty database, connect the database with application by updating .env file

4) run **php artisan migrate** , this will creates all the tables needed into the created database in step 3

5) run 
   **php artisan db:seed --class=AdminSeeder **
   **php artisan db:seed --class=RoleSeeder**
   **php artisan db:seed --class=ModelHasRoleSeeder**

  this 3 command will auto create required values into respective tables

6) Log in using admin account admin@mailsac.com with password 12345678. You can customize this later in database

7) Thats all. Happy coding!
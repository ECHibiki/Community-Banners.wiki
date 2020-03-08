Your system should have composer and npm installed, but if you don't have a lot of memory on your VPS chances are you're going to SCP in the dependencies anyways.

in any case setting up the project requires you to configure the .env file from the .env.example file. This allows you to give Laravel information on your database. <br/>
```php artisan key:generate``` <br/>
```php artisan link:storage``` <br/>
```php artisan migrate``` <br/>

in this order will put your secret key into .env, create a link between the storage directory and public files, and generate the SQL tables. It's in the plans to condense this into a single run-able file.

Currently you will need to use ```npm install``` since certain javascript details are system specific.

More details to come at v1.3
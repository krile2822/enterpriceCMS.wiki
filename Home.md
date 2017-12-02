h1. Wiki

h2. Deployment checklist for starter CMS application


h3. Clone the repository: git clone https://gitlab.dev.icbtech.rs/Web-projects/mfCMS.git  (develop branch)


h3. 1. Run the following commands in terminal:

<pre>
$ composer update ( updating composer.json requirements)

$ npm install (update node packages)
</pre>

h3. 2. If public/storage folder exist, delete it, and recreate with command

<pre>$ php artisan storage:link</pre>

This command creates symbolic link between storage/app/public and public/storage.

h3. 3. Set the languages in the config/app.php file.

Default language variable:  'locale' => 'en' 

<pre>
'locales' => [
        'en' => [
            'name' => 'English',
            'code' => 'en',
        ],
        'next_language' => [
            'name' => 'Language_name_goes_here',
            'code' => 'Language_code_goes_here',
        ], ...
 ],
</pre>
There is the “locales” array. You can add or remove languages. This array will decide is the project multilingual or not. If contains only one language, the project is not multilingual, if contains 2 ore more, the project is multilingual.

One language is mandatory!!! 

If the project is multilingual the URL contains the locale tag.

h3. 4. Set the database credentials in the .env file

<pre>
DB_CONNECTION = mysql
DB_HOST = 127.0.0.1
DB_PORT = 3306
DB_DATABASE = set_database_name
DB_USERNAME = username_goes_here
DB_PASSWORD = password_goes_here
</pre>

h3. 5. Configure the SMTP settings if you need it

<pre>
MAIL_DRIVER = smtp
MAIL_HOST = smtp_host_goes_here
MAIL_PORT = smtp_port_goes_here
MAIL_USERNAME = username_goes_here
MAIL_PASSWORD = password_goes_here
MAIL_ENCRYPTION = encryption_goes_here
</pre>

h3. 6. Run the migrations to create tables in the database

<pre>
$ php artisan migrate
</pre>

h3. 7. Run the seed files to fill the tables with datas

<pre>
$ php artisan db:seed
</pre>

h3. 8. Run the server

<pre>
$ php artisan serve
</pre>

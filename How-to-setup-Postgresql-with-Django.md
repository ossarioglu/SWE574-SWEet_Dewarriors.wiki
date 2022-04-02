# Steps to install Postgresql and make configurations

## Installation and setting up database

* You can download and install relevant Postgres version on your operating system by using this [link](https://www.postgresql.org/download/).
* In order to configure a new database, please run pgAdmin app installed on your pc
* You can use default setup below and defining master password as **sharity**, 

`Server: PostgreSQL`

`owner/user: postgres`
  
`password: postgres`

`database: sharity`

## Installing dependencies to run database at Django project

You need to install psycopg2 at project working area to run Postgres db at your project

`pip install psycopg2`

## Setting up in Django Project

* Ensure that your db is running. You can check by help of this [link](https://www.postgresqltutorial.com/connect-to-postgresql-database/).
* At your project's setting.py file, replace DATABASE dictionary with below:

        DATABASES = {

            'default': {

                'ENGINE': 'django.db.backends.postgresql',

                'NAME': ‘sharity’,

                'USER': 'postgres',

                'PASSWORD': 'postgres',

                'HOST': 'localhost',

                'PORT': '5432',

            } 
* Migrate the database by running command below at project folder
`python manage.py migrate`
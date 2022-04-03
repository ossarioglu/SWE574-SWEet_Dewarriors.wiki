# How to create a virtual environment

**Create Virtual Environment**

`virtualenv -p python3 .`

**Activate/Deactivate Virtual Environment**

`source bin/activate` 

`deactivate`

**Content of Virtual Environment**

`pip freeze`

# Django Setup
**Install Django**

`pip install django`

**List all functions of Django**

`django-admin`

**Create a project**

`django-admin createproject projectName`

OR

`django-admin startproject projectName`
Project runs at server at 127.0.0.1:8000 as default

**Create an app**
* In order to create and app you need to run below command at project folder 

`python manage.py startapp appName`
* Then you need to add this new app into project's settings.py file

`    

     INSTALLED_APPS = [   
        ...
        'appName.apps.BaseConfig',
    ]

**Run Project at Local Host**

`cd projectName`

`python manage.py runserver`

**Manage Database**
In order to use databases, you need to migrate

_CREATE ADMIN_	`python3 manage.py createsuperuser`

_MIGRATION_	`python3 manage.py migrate`

_AFTER UPDATES_	`python3 manage.py makemigrations`

**Objects having pictures on it**
In order to migrate any objects into database having imageField, you need to install "**Pillow**" into project with command below:

`python -m pip install Pillow`
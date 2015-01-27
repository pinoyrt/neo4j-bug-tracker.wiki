# Installation of the Web API on Fedora

Fedora 21 ships with Python 2.7.8, which is sufficient for Django REST Framework.

## Creating a virtualenv and installing Django REST API dependencies

**Don't** install djangorestframework yet. Create a virtualenv first.

    mkdir web-api
    cd web-api
    virtualenv env
    source env/bin/activate
    pip install django
    pip install djangorestframework

If you don't have virtualenv or pip installed, the terminal will offer to install them for you.

## Creating a virtualenv and installing Flask

    mkdir myproject
    cd myproject
    virtualenv env
    . env/bin/activate
    pip install Flask


# Installation on Fedora

Fedora 21 ships with Python 2.7.8, which is sufficient for Django REST Framework.

*Don't* install djangorestframework yet. Create a virtualenv first.

    mkdir tutorial
    cd tutorial
    virtualenv env
    source env/bin/activate
    pip install django
    pip install djangorestframework

If you don't have virtualenv or pip installed, the terminal will offer to install them for you.
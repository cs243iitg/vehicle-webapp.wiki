## Introduction

This web application forms the core of the vehicle management [project](https://github.com/cs243iitg/). It is meant to be used by the security department of a university to manage processes like vehicle registration, entry logs, parking and theft reporting. It caters to the needs of four types of people: security admin, security guard, residents and visitors.

###### Table of Contents
1. [Technical Requirement](https://github.com/cs243iitg/vehicle-webapp/wiki/Technical-documentation#technical-requirement)
2. [Functioning](https://github.com/cs243iitg/vehicle-webapp/wiki/Technical-documentation#general-functioning)
3. [Architecture](https://github.com/cs243iitg/vehicle-webapp/wiki/Technical-documentation#architecture)
4. [Implementation](https://github.com/cs243iitg/vehicle-webapp/wiki/Technical-documentation#implementation)


## Technical requirement

#### Server requirements

The server requires the following technologies:
- [Python](https://www.python.org/) 2 or 3
- [Django](https://www.djangoproject.com/) 1.7 or 1.8

The following django dependencies are being used:
- [Django REST framework](http://www.django-rest-framework.org/) 3.1+
- [Django datetime widget](https://github.com/asaglimbeni/django-datetime-widget) 0.9+
- [Django crispy forms](http://django-crispy-forms.readthedocs.org/) 1.1+
- [Pillow](http://pillow.readthedocs.org/) 2.8+
- [pytz](http://sourceforge.net/projects/pytz/) 2015.2
- [Report Lab](http://www.reportlab.com/) 3.1.44

For installing Python 2 or 3, please go through their [downloads](https://www.python.org/downloads/) page. You can install other server dependencies using pip:

    pip install Django==1.8 djangorestframework django-crispy-forms django-datetime-widget Pillow pytz reportlab

Alternatively, the dependencies can be downloaded from [Python Package Index](https://pypi.python.org/pypi).


#### Client requirements
The website can be run by the client in most of the operating systems via a web browser.
The browser should satisfy the following requirements:
- Firefox 2.0+
- Internet Explorer 6+
- Safari 3+
- Opera 10.6+
- Chrome 8+


## Functioning

#### Permissions

The permissions given to different types of users are:

##### Security Admin
The Security Admin can view and modify any data in the website through Django Admin (/admin).
Through the main website (/vms), he can:
- View entry logs, upload logs as CSV,
- Add and view suspicious vehicle and theft reports,
- Modify and view parking slot status,
- Issue and block entry passes,
- View security guards list, guards on duty and upload these as CSV,
- Update and view Bus timings.
The admin also includes the permissions given to a resident.

##### Security Guard
Security guard can add vehicle logs, view vehicle passes.

##### Resident
A user can register his vehicle, report and cancel theft and suspicious vehicles.

##### Visitor
Visitors can only view the Bus timings.


## Architecture

The relationship between different entities is represented in the following diagram:

***
![Entity Relationship Diagram of vehicle-webapp](https://dl.dropboxusercontent.com/u/6389632/ERD_vehicle-webapp.png)
***


## For developers

##### Django

For developing this website, the developers requires knowledge of the following functionalities of Django:
- Basics of model, view and template architecture as in the [tutorials](https://docs.djangoproject.com/en/1.8/intro/tutorial01/).
- For generating forms directly from models, [ModelForms](https://docs.djangoproject.com/en/1.8/topics/forms/modelforms/) are used.
- Django's default [authentication](https://docs.djangoproject.com/en/1.8/topics/auth/) is used for resident, admin and guard login.
- For reference of different types of fields in models, click [here](https://docs.djangoproject.com/en/1.8/ref/models/fields/).

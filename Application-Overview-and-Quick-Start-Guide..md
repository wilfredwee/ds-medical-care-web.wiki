The purpose of this document is to give a high level description of the application. You should be able to understand enough about the application after reading this that you can start to inspect and make edits to the code.

# Overview
This application is built on Django (https://www.djangoproject.com/) on the backend. Familiarity with Django is **key** to start development. Run through the tutorial to gain familiarity.

The frontends are served through a REST API interface using Django Rest Framework.

For the web frontend, we use jQuery and React.js. Webpack is used to build our files. The web frontend acts as an independent unit, and **does not** use Django's templates.

# Backend
The backend is a very typical REST-only Django backend built on Django Rest Framework. Familiarity with Django Rest Framework is **also key** to start development. Run through the tutorial (http://www.django-rest-framework.org/tutorial/quickstart/) to gain familiarity.

To better understand the application, be sure to look into requirements.txt to see what 3rd party libraries this application is using.

Note that only the user profiles part is implemented in the backend. More models need to be added to support sleep tracking.

# Web Frontend
The web frontend is built using jQuery and React.js (with JSX extension). Understanding these technologies, again, is **key** to start development.

To better understand the Webpack build process that we're using, this blog post is a good start: http://owaislone.org/blog/webpack-plus-reactjs-and-django/

Another key aspect to the design of the frontend is the use of reactive programming (a very, very simplified version). We regularly poll the server to get the latest data and React's components change the UI when the data change.

The UI of the web front end is styled by Bootstrap.
To better understand the application, be sure to look into package.json to see what 3rd party libraries this application is using.

#Quick Start
1. Follow the build instructions from the README.
2. Start making changes to the relevant .py files for the backend.
3. Start making changes to the relevant .js/.jsx files located in assets/js/
4. You should automatically see your changes reflected.
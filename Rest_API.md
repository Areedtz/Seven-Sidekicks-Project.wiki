# Purpose
The Rest API is the bread and butter of the whole project. This is the interface between the user and all the possibilities. Furthermore as the setup is setup on several containers on several different servers, there are rest APIs setup between them too.<br>
This gives the possibility of having the client send requests to a constantly running URL that will then validate the request, start the action if valid and then answer with an appropriate response.

# How it works
The framework used to create the baseline for the API is [Flask-RESTPlus](https://flask-restplus.readthedocs.io/en/stable/). This was the framework we found the easiest to implement and it comes with an automatic SwaggerUI setup, which is great for testing.<br><br>


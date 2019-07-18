# Purpose
The Rest API is the bread and butter of the whole project. This is the interface between the user and all the possibilities. Furthermore as the setup is setup on several containers on several different servers, there are rest APIs setup between them too.<br>
This gives the possibility of having the client send requests to a constantly running URL that will then validate the request, start the action if valid and then answer with an appropriate response.

# How it works
The framework used to create the baseline for the API is [Flask-RESTPlus](https://flask-restplus.readthedocs.io/en/stable/). This was the framework we found the easiest to implement and it comes with an automatic [SwaggerUI](https://swagger.io/tools/swagger-ui/) setup, which is great for testing.<br><br>

## Top API - general_application.py
This API is there to delegate the work between to the appropriate modules. This means that it has a lot of GETS to get all the types of data you might want from the database, furthermore it has a POST for when you want a song or video analyzed which sends the song to the respective server.

## Music API - music_application.py
This API manages adding songs to the pipeline. The pipeline runs the song through all the analysis modules for the services we have made.

## Video API - video_application.py
This API manages taking the chosen video through all the steps of analyzing and finding the faces in the videos.

# Our client specific architecture
We decided that running different servers made the most sense as the different services had different requirements for what was needed to boost their performance.

## API Server
This server is "only" a "delegation of work" server, which means it requires very few ressources. It takes the requests that are sent to it, validates the request, does the requested action and sends an appropriate response.<br>

## Music Analysis Server
This server performs better the more and the stronger cpu cores you give it. This is due to the nature of the framework and how we are analyzing the songs.<br><br>

## Video Analysis Server
This server performs better if it has a GPU, as the processing of the video when it has to find the faces and then afterwards analyze the faces, is better with a GPU.
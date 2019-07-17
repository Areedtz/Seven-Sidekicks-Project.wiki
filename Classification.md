# Purpose
This module is the module that handles all the emotion recognition of music in the program. So this module's purpose is to handle translating a song into some emotion values.

# How it works
The module is split into two submodules: extractor and classifier and then an API Helper file. We will start at the extractor module. (A segmented_audio_analysis.py file also exists but this is only for exporting data manually to a .csv.)

## Extractor
The extractor takes an audio file and then uses an old Essentia extractor script we've downloaded and positioned in another module called **utilities**. This script is called **streaming_extractor_music** and it extracts huge amount of low level data on a song.<br>
This extractor algorithm requires an output path as it spits out a .json file with all the data in it. 

## Classifier
The classifier has been modified quite a lot to the specific use case for the environment we have developed it in. The function we have created takes a file containing the low level data made by the extractor submodule and then returns high level data with all the emotions that are available and the confidence the algorithm has in those emotion results.<br>
This is quite specific, becuase we removed the choice of analysing the data for only a select amount of emotions because that case was not interesting to our use cases.<br>
In practice this means that we have created a profile file that includes all emotions, that this algorithm is hardcoded to use everytime the function is run.<br>
The module then formats the data and throws it into touples that it returns.

## api_helper.py
This file was created to boil what this whole module does down into one file, so the API could call just a single function and then have exactly what it needs done.<br>
This results in this file taking a song ID and a path to the specific song in the music library. It then extracts the low level data from the song. Following that, it analyses the low level data, spits out the high level data, formats it, creates a database connection and transfers the data.

## segmented_audio_analysis.py
This file was created to have a way of easily creating some testable data that is put out in a .csv file.<br>
This function takes a file or an entire folder and runs it through the mill of extracting data and spitting out high level data and then formats it to a .csv file. 
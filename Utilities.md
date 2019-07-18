# Purpose
This module was created because we found ourselves writing the same code over and over again in different places in the code base. So we made a utilities folder containing solutions for some of the more general code tasks we ran into.<br>
It evolved a bit as we added a subfolder called "ressources" where we added general ressources we needed throughout the development of the project. Examples here are that we found custom extractors and pretrained models for when analyzing low-level data.

# How it works
As utilities are a very broad definition, I'll try to define all the different things we ended up using the module for and how it works.

## File Handler
Was originally created because we had huge issues with handling the different paths from input from outside the system.

### audio_loader.py
This makes the general use of the following two Essentia functions quite easy:
- [MonoLoader](https://essentia.upf.edu/documentation/reference/streaming_MonoLoader.html)
- [AudioLoader](https://essentia.upf.edu/documentation/reference/streaming_AudioLoader.html)

### handle_path.py
Returns the absolute path to the file you give it.

## Ressources
Originally created to contain a non-copywrited song we could have on Github

### Extractors
The [extractors](https://essentia.upf.edu/documentation/extractors/) are some old extractors no longer on the main Essentia branch but they were the ones that created the correct low-level data for the algorithms we were using. That is why we have a folder of all of them. 

### Models
These are [pre-trained models](https://essentia.upf.edu/documentation/svm_models/) that the algorithm we use to determine mood uses to determine whether or not something is or is not emitting a certain emotion. These are models trained for Essentia specifically.

### timbre_moods_profle.yaml
This is the profile that the algorithm for analyzing low-level data uses to determine what a mood is defined by. This file can be edited to contain more or less of the emotions / other pre-trained models Essentia offers.

## config_loader.py
This thing opens and reads the projects config file and returns a dictionary with all the data.

## get_song_id.py
Uses regex on the filename to isolate the ID of a song.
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


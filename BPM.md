# Purpose
This module was implemented as a way for us to get data about the Beats Per Minute in a song.

# How it works
The module has a main function called **get_song_bpm** which does exactly what it says. The input is raw audio, which means that an .mp3 or an .wav does not work. It needs to be run through the MonoLoader algorythm, which downmixes it to mono and resamples it the rates do not match.<br>
When the raw audio has been created it can be sent to the main function **get_song_bpm** that uses the standard Essentia algorythm called **[Rhythem Extractor 2013](https://essentia.upf.edu/documentation/reference/std_RhythmExtractor2013.html)**. From this algorythm we extract the BPM and the its confidence in that BPM.


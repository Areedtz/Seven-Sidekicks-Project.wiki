# Purpose
The purpose of this module is to extract the relevant loudness values Essentia's algorithms were able to deliver. These values were determines to be: 
- Max Loudness
- Integrated Loudness
- The Loudness Range

# How it works
The main function in the module takes an audio loaded song, which an be read more about in the [utilities module](Utilities). We then create a [pool](https://essentia.upf.edu/documentation/design_overview.html?highlight=pool#pool) that the audio loader fills up with the information needed for the [LoudnessEBUR128](https://essentia.upf.edu/documentation/reference/streaming_LoudnessEBUR128.html) to run. We then extract the info we need from the pool and return that.

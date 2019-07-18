# Welcome to the Seven-Sidekicks-Project's wiki!
The focus of this project has been creating a versatile setup for generating emotion(and music technical) values for audio and video content. This service is setup in Docker and has an API that provides an interface for the program and allows you to make calls to the program with HTTP requests.
<br>

The Emotion Features mainly use the framework [Essentia](https://essentia.upf.edu/documentation/index.html). The framework provides a lot of base algorithms just when installing the framework and then you can manually add the functionality of other algorithms too.<br>
These algorithms both include extractor algorithms that extract low level data about raw audio and algorithms that can analyse that low level data and can produce more high level data. An example of this high level data could be the determination of whether a song is happy or not.<br><br>
The usual flow of data is as follows:
- You input an audio file
- The audio file is analysed by an extractor algorithm that outputs the low level data
- The low level data is analysed by an algorithm that compares the data to a profile of what the wished emotion is defined as.
- The algorithm then spits out high level data consisting of a result and how confident it is in its conclusion.
<br>

# The Modules of the Program

## [BPM](BPM)


## [Classification](Classification)


## [Database](Database)


## [Loudness](Loudness)


## [Rest API](Rest_API)


## [Similarity](Similarity)


## [Utilities](Utilities)


## [Video Emotion](Video_Emotion)


# Purpose
This module's goal is to be able to extract faces from video and anlyze the emotions on those faces. In relation to the other modules that has to do with tagging music with emotions this module was intended to look at videoes where the music was playing in the background and then conclude what kind of emotions in faces the music was being associated with.

# How it works
First there is the facial recognition submodule that performs exactly the action it describes. It looks at all the frames of the video you give it and returns a dictionary of all the frames it found with a face or several faces in them.<br>
Then the emotion_tagger submodule looks at all the faces and gives them a value for what kind of emotion it believes is being portrayed. Right now this is split between 7 emotional values:
- Anger
- Disgust
- Fear
- Happy
- Sad'
- Surprise
- Neutral


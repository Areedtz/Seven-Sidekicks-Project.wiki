# Purpose
Thie module was created to make the different kinds of database setups we needed easier to setup and to make the different types of connections we were making to the databases easier to do.<br>

The module was split into two submodules: **sql** and **mongo**.

## Mongo
### Audio
The audio submodule has 2 components. 

#### song_segment.py
This component handles all the database connections that has to do with segmented songs. This is currently only used for similarity as that module is coded around 5 second segments.

#### track_emotion
This component handles everything that has to do with storing emotion data about a song.

### Video
Under video we have 4 components.
#### video_emotion.py
This component functions as the database connection and the component that has the functions you need to manipulate the data that has to do with videos that have a song linked to them too.
#### video_emotion_no_song.py
This component functions as the database connection and the component that has the functions you need to manipulate the data that has to do with videos that do not have a song linked to them.
#### video_emotion_database.py
The "schema" for the MongoDB defining all the basics of the MongoDB for the video data that has songs linked to them.
#### video_emotion_database_no_song.py
The "schema" for the MongoDB defining all the basics of the MongoDB for the video data that has no songs linked to them.

### database.py
This is the baseline database component, that make the connections able to happen by defining the standard funtions like "find()" and "insert()", etc.

### storinator.py
This is the baseline interface for the different types of databases we have.

## SQL
This is the SQL setup, so that if you want to store the emotion data of the songs in an SQL based database, you would be able to use this schema. It defines the database and all the functions you would need to post and get from the database.





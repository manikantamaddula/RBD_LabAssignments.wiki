Following are the tasks for lab assignment 3:

Development of Video Processing Application

1)Dextro makes videos discoverable, searchable, and curatable using machine learning.
Implement an application for video annotation using the Dextro REST API.
https://www.dextro.co/

Use Case:

Clarifai API is used to get annotations of objects from frames in the video. OpenIMAJ API is used to get key frames from the video. SO, tags are identified for key frames in a video and from that we can identify the main objects or things from the video.

Metadata of video: https://www.dropbox.com/s/9sp70q49dk35vhv/Lab3_1.PNG?dl=0

Sample KeyFrame: https://www.dropbox.com/s/l6l8rj503im3j9x/keyframe1.jpg?dl=0

Sample Key Frame tags Output: https://www.dropbox.com/s/tdm9p0io1tdaheb/Lab3_3.PNG?dl=0


2) 
Implement a video application using shot transition (called the key frame detection)
technique covered in Tutorial 3 for an interesting use-case related to your project.
Construct a short video using key frames. Also, generate the metadata (such as video
length, number of frames, main frames).

For Example,

Given a video of 4 minutes with 1000 frames is reduced to 1 minutes with 250 frames
using video production and key frame detection.

Use Case:
A short video from Olympics gymnastics is used to try and analyze if we could identify any particular type of activity in it.

Source: https://www.youtube.com/watch?v=xnjvWVMgQu0

One of the kay frames identified: https://www.dropbox.com/s/l6l8rj503im3j9x/keyframe1.jpg?dl=0

Run the Code to see reconstructed video playing.
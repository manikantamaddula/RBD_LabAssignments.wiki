Following are the tasks for lab assignment 7 & 8:

Development of Simple Kafka -Storm Application (Ref to the diagram given below) 

Implement  a  client  application  for  your  video  data,  where  the  features,  key  frame  and metadata is extracted and sent over to Storm using Kafka.  

The Storm performs different analytics such as number of key frame, number of sift features for particular video on the data received from the Kafka Spout.  Make sure to have multiple bolts to perform different analytics.



Here for the input I gave is a video of gymnastics game at Olympics. In the Kafka Producer application it can extract features, individual frames, metadata and keyframes from them and send data. 

Inside storm metadata is collected using a KafkaSpout. Then its sent to different bolts. Inside bolts analysis like counting number of keyframes features etc is done. A kafka bolt is used to send data. 

A kafka consumer is used to consume this data and that is saved in mongoDB.


Input source: https://www.youtube.com/watch?v=xnjvWVMgQu0

One of the kay frames identified: https://www.dropbox.com/s/jaomyv401lq4am0/keyframeLab6_0.jpg?dl=0

Extarcting Metadata etc Screen Shot: https://www.dropbox.com/s/dciguevn1ee9tni/Lab6_1.JPG?dl=0

Kafka Producer screen shots:

https://www.dropbox.com/s/zpm2s3kjyr541rj/lab7%20kafka.JPG?dl=0

https://www.dropbox.com/s/ywda1z8rminvtjc/lab7%20kafka2.JPG?dl=0

https://www.dropbox.com/s/eywok54uhwwddz5/lab7%20kafka3.JPG?dl=0

https://www.dropbox.com/s/grds8ctbupv5aso/lab7%20kafka4.JPG?dl=0


Storm screen shots:

https://www.dropbox.com/s/uq8mibso3y3wthj/lab7%20storm%20emit.JPG?dl=0

https://www.dropbox.com/s/eabztx3i1ww2376/lab7%20storm%20visualization.JPG?dl=0

https://www.dropbox.com/s/16hytdsj4v4pb7q/Lab7_storm%20submitted.JPG?dl=0


Kafka Consumer screen shots:

https://www.dropbox.com/s/8rludefdjtsn9d8/lab7%20kafka%20consumer.JPG?dl=0

https://www.dropbox.com/s/lmzjz6bc34xv0l6/lab7%20mongo.JPG?dl=0

https://www.dropbox.com/s/l1e1g865nw6d9b1/lab7%20mongo2.JPG?dl=0



Panapto Video Link: https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=5b9e60d7-b1ae-412c-9f41-ec47e0a52937
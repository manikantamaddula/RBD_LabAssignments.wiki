Following are the tasks for lab assignment 5:

Development of Video Classification Application

1)Implement a video application similar to Lab 4 for an interesting use-case related to your project. Use  your  own  Classification  Model  based  on  Random  Forest  /  Decision  Tree built  on  Spark  MLLib  and  annotate  the  frames  (for  any  given  video  or  webcam)  with bounding box and text. Report F-Measure, Precision, Recall and Confusion Matrix. 

Use Case:

For example consider a team sport say football. Use case is to identify players of different teams. So, we will have two teams to be classified. For example I considered Iowa vs Northwestern teams. This can be extended to many teams or to identify refery and different team players and coach etc,. i.e. several actors under consideration.

Here for the input I gave single player image from both the teams to recognize objects from video. But for the test purpose I used images with multiple players in it. Still classification performed well with accuracy of 50%. It may have performed well with appropriate training data since we are testing multiple object recognition.

Input source: http://youtube.com/watch?v=YYzkOr9c3xU

Decision Tree output: https://www.dropbox.com/s/1jxnjset03mmnny/Lab5_DT.JPG?dl=0

Random forest output: https://www.dropbox.com/s/s5j15tzi22z8x5w/Lab5_RF.JPG?dl=0

Model object is static i.e. we predefined the model Image file.

Panapto Video Link: https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=3cfeaec1-a27e-4741-98cf-69627b2007e3
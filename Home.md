Lab 4 for python deep learning.
In this lab we were tasked with changing data sets for text models. We found our data set on wiki and used a paragraph from it. For our last task we had to find a new image data set. After doing a quick google search for CIFAR-10 we were able to find a data set with new images that would allow us to test it and get an accuracy. The main objective of this lab was to try and figure out if Cnn or Rnn will result in a better accuracy if using the same data set. Below I will discuss and show our finding from this lab.

Our first test was on the Cnn model. As I said above we used a data set pulled from wiki and put into our file to read. To our surprise the accuracy for this data was 97% which is really good for any model being used. Although we were curious if the accuracy could get better or if it was a fluke we changed some parameter around and got a lower accuracy but only by a couple percent. With that finding we are able to conclude that the original parameters used are the better option and that the results are not a fluke. Below will show the parameters that we used the output given to us.

[cnn](https://github.com/Schmidty88/Lab4_DL/blob/master/Documentation/CNN/CMM_parameters.PNG)

[cnn](https://github.com/Schmidty88/Lab4_DL/blob/master/Documentation/CNN/CNN_output.PNG)

I will also the changes that were made to the parameters and the output for that as well.

[cnn](https://github.com/Schmidty88/Lab4_DL/blob/master/Documentation/CNN/CNN_parameters_change.PNG)

[cnn](https://github.com/Schmidty88/Lab4_DL/blob/master/Documentation/CNN/CNN_output_change.PNG)

As we move onto the second part of this lab we will now be testing the Rnn model. As before we will use the same data so that the results that we can compare the models together and figure out which one has the better accuracy. On the first run for this one we didnt get as good out puts with an accuracy of 52%. After changing some parameter we were able to get a best of 87%. Although this isn't as good as Cnn we knew we had one more option to try. With the rnn model we are using LTSM the first couple trials were all done with basic so changing our LTSM to multi and setting the parameters back to normal we get a accuracy of 59%. Then after changing the parameters to previous best we got a 97% accuracy matching the Cnn model. Below I will be showing the code and the outputs for the trails.

Outputs
[rnn](https://github.com/Schmidty88/Lab4_DL/blob/master/Documentation/Rnn/output_screenshot_excel.PNG)

Code
[rnn](https://github.com/Schmidty88/Lab4_DL/blob/master/Documentation/Rnn/screenshot_rnn.PNG)
[rnn](https://github.com/Schmidty88/Lab4_DL/blob/master/Documentation/Rnn/screenshot_rnn.1.PNG)

In this part we also used tensorFlow to help examine the data and accuracy and loss. Below are the graphs.
Accuracy
[rnn](https://github.com/Schmidty88/Lab4_DL/blob/master/Documentation/Rnn/rnn_acc_tf.PNG)

Loss
[rnn](https://github.com/Schmidty88/Lab4_DL/blob/master/Documentation/Rnn/loss_rnn_tf.PNG)

TensorBoard Graph
[rnn](https://github.com/Schmidty88/Lab4_DL/blob/master/Documentation/Rnn/graph_rnn_tf.png)

While comparing the acccuracy between these two models I can easily say the better one to use is the Cnn. Even thoug we were able to achieve the same accuracy in the two the Cnn has a lower loss and didn't need to altered from the original parameters. Although I still wouldn't count out Rnn because the run time for the model is significantly faster. 

For the last part of our lab we were tasked to change the data in our Cnn image model. After google searching for a new data set to find we found one that had 10X10 image set. We were able to directly download the .gz and implement it into our code. 

[image](https://github.com/Schmidty88/Lab4_DL/blob/master/Documentation/Data.PNG)

Runnning this code yieled a 97% accuracy as well and that tells us that this model was able to successfully able to read the images in our dataset. Although for this we did have to change the read out layer to achieve that accuracy.
Below I will post the code for this model.

[image](https://github.com/Schmidty88/Lab4_DL/blob/master/Documentation/image.PNG)
[image](https://github.com/Schmidty88/Lab4_DL/blob/master/Documentation/image2.PNG) 

The output for the code above looks like
[image](https://github.com/Schmidty88/Lab4_DL/blob/master/Documentation/CMM_image_screenshot.PNG)
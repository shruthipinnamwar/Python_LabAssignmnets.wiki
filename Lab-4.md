# Welcome to the deep learning lab 4 wiki!
# Objective : 
### Comparing the accuracy, loss results obtained from applying CNN, RNN and LSTM on the same data set.
# Solution :
### Used CNN method, LSTM Method and SimpleRNN Method . Used IMDB dataset which has data about movie reviews
# Steps involved :
### *  Importing Libraries
### *  Importing the dataset(same for all).
### *  Setting Parameters
### *  Loading the data
### *  Training
### *  Testing
### *  Building Model
### *  Adding Sigmoid or necessary functions
### *  Optimizer(Adams used)
### *  Evalauting Accuracy
# SOurce Code :
https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab%204/lab4/Source/CNN.py
https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab%204/lab4/Source/RNN.py
https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab%204/lab4/Source/LSTM.py
# References : 
* https://github.com/keras-team/keras/blob/master/examples/cifar10_cnn.py
* https://elitedatascience.com/keras-tutorial-deep-learning-in-python
* https://github.com/keras-team/keras/blob/master/examples/imdb_cnn.py
# Observations : https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab%204/lab4/Documentation/lab4observations.xlsx


# CNN
### Result :
### Loss: 0.5945 
### Accuracy: 0.7510 

![](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab%204/lab4/Documentation/0.1.PNG)
![](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab%204/lab4/Documentation/0.PNG)
# RNN
### Result : 
### Loss : 0.4106148838996887
### Accuracy : 0.8142800045013427
![](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab%204/lab4/Documentation/1.1.PNG)
![](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab%204/lab4/Documentation/1.PNG)
# LSTM
### Result : 
### Loss : 0.371013445854187
### Accuracy :0.83635999917984
![](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab%204/lab4/Documentation/2.1.PNG)
![](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab%204/lab4/Documentation/2.PNG)

# When we compare the results of all the 3 models, LSTM has high accuracy and low loss compared to CNN and RNN.
# RNN has high accuracy compared to CNN.
# Processing time was also low for LSTM. SO we can infer that LSTM is optimal model for text classification.


***
***

# Problem 4
## Source code: [https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab%204/CNNmodel.py](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab%204/CNNmodel.py)
![Screenshot1](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab%204/Lab4Problem4_screenshot1.png)
![Screenshot2](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab%204/Lab4Problem4_screenshot2.png)
![Screenshot3](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab%204/Lab4Problem4_screenshot3.png)
## Tensorboard:
![Tensorboard1](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab%204/Lab4Problem4_tensorboard1.png)
![Tensorboard2](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab%204/Lab4Problem4_tensorboard2.png)
## Data comparison:
[https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab%204/Lab4Problem4_data.xlsx](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab%204/Lab4Problem4_data.xlsx)
## References: [CIFAR-10 dataset taken from Learning Multiple Layers of Features from Tiny Images, Alex Krizhevsky, 2009](https://www.cs.toronto.edu/~kriz/cifar.html)
***

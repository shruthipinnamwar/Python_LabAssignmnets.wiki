# Deep Learning Lab 3
### By,
### Pinnamwar Shruthi
### Class Id 25
### Williams,Katherine Elizabeth
### Class Id 39

# Problem 1 Logistic Regression: 
## Source Code : https://github.com/shruthipinnamwar/Python_LabAssignmnets/tree/master/DL%20Lab-3/Source%20Code%201-Logistic%20Regression
## Machine Learning dataset : http://archive.ics.uci.edu/ml/datasets/Breast+Cancer+Wisconsin+%28Diagnostic%29
### The data set has data about Breast Cancer. The colums are : 
*  sample code number
*  clump thickness
*  uniformity of cell size
*  uniformity of cell shape
*  marginal adhesion
* single epithelial cell size
*  bare nuclei
*  bland chromatin
*  normal nucleoli
*  mitoses
*  class (2 = benign, 4 = malignant)
### The value in the last column represents what type of cancer it is
### 2 = benign
### 4 = malign
### Here, Classifier is taken for 10 predictors to find out whether a breast cancer tumor is benign or malignant.
The logistic regression model is implemented using TensorFlow. Overall accuracy of the model was 67%.
## Source Code Screenshot 
![https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab-3/Documenation/1.PNG](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab-3/Documenation/1.PNG)
## Result Screenshot with output for 100 runs/iterations: 
![https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab-3/Documenation/2.PNG](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab-3/Documenation/2.PNG)

## Changing the Hyperameters:
### Here Iam changing the hyperamteres like Learning rate to 0.3 and iterations to 1000
### However, when I compare the results of both,I could not find any difference in the Accuracy.
### Both are 67%
## Source Code Screenshot
![https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab-3/Documenation/3.PNG](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab-3/Documenation/3.PNG)
## Result Screenshot output for iterations of 1000: 
![https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab-3/Documenation/4.PNG](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab-3/Documenation/4.PNG) 
## Tensor Board: 
![https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab-3/Documenation/png%20(1).png](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab-3/Documenation/png%20(1).png)
![https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab-3/Documenation/.png](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab-3/Documenation/png.png) 
References : http://archive.ics.uci.edu/ml/datasets

***

***

# Problem 2: Word embedding
## Source code: https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab-3/Word2Vec.py
## Dataset: https://www.gutenberg.org/files/1063/1063-h/1063-h.htm
## Hyperparameters:
### I reduced the embedding size from 150 to 10.  Not only did it make the program run much faster, it made the loss at almost every step significantly smaller.
### I changed the model learning rate from 0.01 to 0.50.  The program ran at about the same speed, and the loss was larger at first--but as the program ran, the loss decreased from the original model learning rate.
### I changed the valid size from 16 to 5.  
## Source code screenshots: 
![https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab-3/Scrn1.png](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab-3/Scrn1.png)
![https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab-3/scrn2.png](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab-3/scrn2.png)
![https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab-3/Scrn1.png](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab-3/Scrn1.png)
![https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab-3/scrn3.png](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab-3/scrn3.png)
![https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab-3/scrn4.png](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab-3/scrn4.png)
![https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab-3/scrn5.png](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab-3/scrn5.png)
![https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab-3/scrn6.png](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab-3/scrn6.png)
![https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab-3/scrn7.png](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/DL%20Lab-3/scrn7.png)
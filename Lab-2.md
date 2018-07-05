# Question 1
# Linear Discriminant Analysis

### Source code:
### Source code [here](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/lab2/prblem1-linearregression.py)
![https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/lab2/documentation/3.PNG](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/lab2/documentation/3.PNG)
### Result Screenshot
![https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/lab2/documentation/4.PNG](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/lab2/documentation/4.PNG)
### References : http://www.thejavageek.com/2018/04/30/linear-discriminant-analysis-using-python/
# Logistic Regression vs Linear Discriminant Analysis
### Logistic Regression :
* Logistic regression is intended for two-class or binary classification problems.
* Unstable With Well Separated Classes. 
*  Logistic regression can become unstable when the classes are well separated.
* Logistic regression can become unstable when there are few examples from which to estimate the parameters.
### Linear Discriminant Analysis
* Linear Discriminant Analysis does address each of these points and is the go-to linear method for multi-class * * classification problems. Even with binary-classification problems, it is a good idea to try both logistic regression and * linear discriminant analysis.
* Linear Discriminant, consists of statistical properties of your data, calculated for each class. For a single input variable (x) this is the mean and the variance of the variable for each class. For multiple variables, this is the same properties calculated over the multivariate Gaussian, namely the means and the covariance matrix.

# Question 2
# SVM Classification
### Source code:
### Steps: I chose a dataset, loaded the set into x and y variables, and split the data into testing and training data.  I then applied SVC using the linear kernel and using the rbf kernel.  I then plotted the data and observed the differences between the two kernels.
### Source code [here] (https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/lab2/Two.py)
###![https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/lab2/twoScreencap1.png]
(https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/lab2/twoScreencap1.png)
###![https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/lab2/twoScreencap2.png]
(https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/lab2/twoScreencap2.png)
![https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/lab2/twoScreencap3.png]
(https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/lab2/twoScreencap3.png)
![https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/lab2/twoScreencap4.png]
(https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/lab2/twoScreencap4.png)
![https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/lab2/twoScreencap5.png]
(https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/lab2/twoScreencap5.png)
### References : https://stats.stackexchange.com/questions/73032/linear-kernel-and-non-linear-kernel-for-support-vector-machine
# Two factors
### LInear kernel optimization is faster
### Nonlinear kernels tend to be better at predicting performance

# Question 3
# NLTK
### Source code:
### Steps: Here I am importing a text file and applying tokenezing,lemmatizing, POS tagging to exclude verbs and also have taken an array of unnecessary words which I want to exclude. Then I applied bigrams, counted frequency of each bigram, printed sentences which have most common words(high frequency words from above)
### Source code [here](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/lab2/prblem3-nlp.py)
![https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/lab2/documentation/7.PNG](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/lab2/documentation/7.PNG)
### Result Screenshot
![https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/lab2/documentation/8.PNG](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/lab2/documentation/8.PNG)

# Question 4
# K Nearest Neighbors
### When we use the k nearest neighbor algorithm, the value we assign to k is very important.
### When k is larger, the accuracy of the algorithm is higher.  This is due to the fact that there are more centroids and, therefore, more clusters.  More clusters means that each point gets, if not the best possible fit, a very good, very accurate fit (even if it is not perfect.)  Meanwhile, fewer centroids lead to fewer clusters, which lead to points being assigned to inaccurate clusters because there is nothing better to put them in.
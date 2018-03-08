**# LAB ASSIGNMENT 3**

### Author
Name## -Sulochana Rani Mulpuri

Class id-31

Umkc mail-srmvb4@mail.umkc.edu

Deadline- 3/7/2018
***

**LabAssignment Tasks**

objective:o	Making a prediction on the dataset using LDA,applying linear regression ,logistic regression,rbf ,lemmetisation,tokenisation and knn.

Features:

    1. Proper indentation

    2. Easy understanding

    3. Loops

    4. Usage of inbuilt keywords

**Task 1**

_Objective_:Pick any dataset from the dataset sheet in class sheet and make one prediction model using your imagination with Linear Discriminant Analysis* 

_Input and Output:_

The output will be the the plot of LDA of iris data
![](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/lab3/documentation/12.PNG)



_Code snippet:_

Here, first of all i have implemented libraries like matplotlib,sklearn,scipy. Then i have Import the dataset,
iris,then i have split the data set into training set and testing set.Then feature scaling to the datasets .Then i have implemented LDA. Plotted the results .
![](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/lab2/documentation/Capture.PNG)






LDA depends on presumptions of multivariate typicality and fairness of covariance lattices of the 2 gatherings (in populace); it is additionally bad tempered to anomalies and to uneven n's; the indicators ought to regularly be interim scale. All that isn't required by LR which is in this manner all the more generally strong. Likelihood of characterization is evaluated in LDA in a roundabout way by equations, for example, Bayes' however straightforwardly in LR. All things considered, when all suspicions for LDA are pleasantly met LDA is to some degree better than LR from a measurable point of view.



References:
stackoverflow

**Task 2**

_Objective_:
Implement Support Vector Machineclassification, 1)Choose one of the dataset using the datasets features in the scikit-learn
2)Load the dataset
3)According to your dataset, split the data to 20% testing data, 80% training data(you can also use any other number)
4)Apply SVC with Linear kernel
5)Apply SVC with RBF kernel
6)Report the accuracy of the model on both models separately and report their differences if there is
7)Report your view how can you increase the accuracy and which kernel is the best for your dataset and why


_Input and Output:_

Accuracy of linear kernal is 0.96
Accuracy of rbf kernal is 1

so for my data set rbf kernal is best.

![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/lab3/documentation/2.2.PNG)

_Code snippet:_

i have implemented everything as i mentioned in my objective.first of all i imported the packages, then imported dataset iris then split the testing data,and training data.Then i fit the svm to the training set. And then predicted the test results.Plotted the accuracy of linear model and rbf.

![3rd](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/lab3/documentation/2.1.PNG)

References:
w3

**Task 3**

_Objective_

Write a program  Take an Inputfile. Use the simple approach below to summarize a text file:
-Read the file-Using Lemmatization, apply lemmatization on the words
-Apply the bigram on the text-Calculate the word frequency (bi-gram frequency) of the words(bi-grams)
-Choose top fivebi-gramsthat has been repeated most-Go through the original text that you had in the file
-Find all the sentences with those most repeated bi-grams-Extract those sentences and concatenate
-Enjoy the summarization


_Input and Output:_

output is lemmetised words,Bigrams,top 5 bigrams, concatinated bigrams 

![4th](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/lab3/documentation/3.3.PNG)

_Code snippet:_

I have read the data from input.txt file.Then done tokenization ,lemmetization is done on that tokenized words using WordNet Lemmatizer function.Found the bigrams from the tokenised words using ngrams function and giving the value as 2.Using FreqDist calculated the 5 most common bigrams,Using for loop i concatinated all of those.

![5th](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/lab3/documentation/3.1.PNG)
![5th](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/lab3/documentation/3.2.PNG)


References:
geekforcodes

**Task 4**

_Objective_:Report your views on the k nearest neighbor algorithm when we change the K how it will affect the accuracy. Provide a good justification about the changes of the accuracy when we change the amount of K.

_Input and Output:_
Accuracy is 0.9 for k=1 and it icreased for k=5 and it is reduced for k=10 then again got increase for k=15,and it got decreased for k=50.

![6th](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/lab3/documentation/4.2.PNG)

_Code snippet:_

i have imported libraries like neighbors and datasets from sklearn and loaded the dataset iris then split the dataset into training and testing set.Foung the accuracy for each k value.
![7th](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/lab3/documentation/4.PNG)

from my observation accuracy decreases majorly if the k value gets increased,The accuracy for those cases should be evaluated with a cross validation and not only with a single fold. Using cross validation will probably result in higher accuracy for all algorithms. . This dataset is extremely basic, so perhaps we can't note noteworthy change in the calculations.
References:
w3schools


**# Deployment:** 
Code has executed in IDE pycharm environment using Python 3 language by creating folder which has all the pycharm files with .py extension

**# limitation**:version compatibility.

source code link:

https://github.com/sulochanamulpuri/python-deep-learning-labassignments/tree/master/lab3/source


**Thankyou**
# Introduction

Implement the Text classification with CNN model with new data sets (against 5 datasets).

# Objectives


The target for this lab is for us to figure out how to do text classification with cnn model in Tensorflow.And show the graph in tensorflow thereby change the hyperparameter and compare the result.

# Methods


first of all, i  am using 5 datasets here,  




# Workflow


Preparing the data.
Extracting the labels and feautures
One hot encoding
Splitting the data into training and testing.
Construct a model.
Prepare the model against training data
Figure the accuracy of the model against testing information 
The dataset I use for this lab is IRIS dataset from sklean. This dataset contains 3 one of a kind sorts of irises' petal and sepal length (more data on this dataset).


# Parameters



Number of execution: 120 (the size of the dataset)
Learning rate for optimizer: 0.002


# Evaluation



loaded iris dataset ,and converted into dataframe

To make the calculation more proficient, I push the features and labels into one hot encoder at that point encode the two features and labels  before I push them to the model. Thusly, it will accelerate the calculation time for the model and spare assets.

I split the data into 80% of training data and 20% of testing data to test the accuracy. 

I make a few factors here for building the logistic model and testing for precision of the model

I create the loss function and optimizer for the logistic regression. The loss function will be use against labels and logts. The optimizer will use gradient descent to minimize the loss.


Output will be


![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machinelab1/docmentation/Capture.PNG)

![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machinelab1/docmentation/Capture1.PNG)

![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machinelab1/docmentation/Capture3.PNG)

![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machinelab1/docmentation/Capture4.PNG)

![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machinelab1/docmentation/output.png)









# Conclusion


The accuracy got increased as the number of iterations increased and loss got decreases.

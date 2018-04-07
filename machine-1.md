# Introduction


To know how to implement logistic regression with a new dataset,and need to show the graph in tensorflow.

# Objectives


The target for this lab is for us to figure out how to utilize logistic regression in Tensorflow

# Methods



I pick IRIS dataset from sklean. I will utilize pandas dataframe to set up the IRIS information I stack from sklean. At that point I will extricate the two features and marks out from dataframe. To make calculation simpler, I utilize one hot encoding for the two features and names. To test the accuracy of the model, I split the information into training and testing datasets. Now, I complete the data preparation phase. At that point I build the model with logistic regression. Then calculated loss function. . So as to enhance the model, I likewise create the optimizer with gradient descent and  to limit the loss. Now, both the data and model are prepared to be utilized. At that point I make a TensorFlow session to prepare the logistic regression show with preparing data at that point test the exactness of the prepared model against the testing information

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

![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machinelab1/docmentation/output.PNG)









# Conclusion


The accuracy is 0.93 , which is very high ,this means we can accurately calculate the features and labels.

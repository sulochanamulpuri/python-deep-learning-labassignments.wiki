# Introduction

Implement the Text classification with CNN model with new data sets i.e against 5 datasets.

# Objectives


The target for this lab is for us to figure out how to do text classification with cnn model in Tensorflow.And show the graph in tensorflow thereby change the hyperparameter and compare the result.

# Methods


first of all, i have imported all the packages needed.Then created placeholders for input, output and dropout so to keep track of l2 regularisation loss.Then In many neural network libraries, there are 'embedding layers', like in Keras or Lasagne.Word embeddings provide a dense representation of words and their relative meanings.Word embeddings can be learned from text data and reused among projects. They can also be learned as part of fitting a neural network on text data.And for each layer created convolution and embedding layer so that it will make the explicit assumption that the inputs are images, which allows us to encode certain properties into the architecture. These then make the forward function more efficient to implement and vastly reduce the amount of parameters in the network.Then applied non linearity an done maxpooling over the outputs which is like  a sample-based discretization process. The objective is to down-sample an input representation (image, hidden-layer output matrix, etc.), reducing its dimensionality and allowing for assumptions to be made about features contained in the sub-regions binned.After that added dropout and presented the final scores and predictions,After that calculated accuracy and loss.


   In the training data,I loaded the parameters,modeled the parameters and done the data preparation by loading the data,and build the vocabulary thereby dividing the training and testing data.plotted summaries like accuracy and loss.




# Workflow


->installed packages 
->done embedding and maxpooling the outputs
->in the training data loading the parameters 
->building the vocabulary
->dividing the datasets into testing and training dataset.
->plotted summaries like accuracy and loss


# Datasets

used Iris data sets having 5 classes.


# Evaluation



loaded iris dataset ,and converted into dataframe




![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machinelab2/documentation/1.jpeg)

![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machinelab2/documentation/2.jpeg)

![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machinelab2/documentation/3.jpeg)

![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machinelab2/documentation/4.jpeg)

![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machinelab2/documentation/2.1.jpeg)



![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machinelab2/documentation/2.2.jpeg)

![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machinelab2/documentation/2.3.jpeg)

![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machinelab2/documentation/2.4.jpeg)

![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machinelab2/documentation/2.5.jpeg)


![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machinelab2/documentation/2.6.jpeg)


![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machinelab2/documentation/2.7.jpeg)


![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machinelab2/documentation/2.8.jpeg)


![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machinelab2/documentation/output%202.1.1.jpeg)



![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machinelab2/documentation/output%202.1.2.jpeg)



![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machinelab2/documentation/o1.jpeg)


![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machinelab2/documentation/o2.jpeg)


![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machinelab2/documentation/o3.jpeg)


![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machinelab2/documentation/o4.jpeg)


![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machinelab2/documentation/o5.jpeg)


![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machinelab2/documentation/o6.jpeg)


![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machinelab2/documentation/o7.jpeg)


# Conclusion


The accuracy got increased as the number of iterations increased and loss got decreases.

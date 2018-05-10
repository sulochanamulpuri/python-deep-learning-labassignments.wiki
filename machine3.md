# Introduction

1. Implement the Text classification with CNN model with new data set which is not used in 
class
2. Implement the Text classification with RNN model with new data set which 
is not used in 
class
3. Implement the Text classification with LSTM model with new data set which is not used in 
class
4. Compare results of CNN, RNN and LSTM for text classification (same data set for 3 models 
for comparison) and describe, which model is 
best for text classification based on your results


# Objectives

The main objective is to find out which classification is best for my dataset.


# Methods

i)Text classification using cnn model.
I have used mnist dataset,where I have done maxpooling layer,then I have trained parameters like learning rate,training steps e.tc and then loaded network parameters, After that wrote the code to give the input to the graph.The layers are stored with weight and bias and their after the constructed model using convolution and used softmatrix .Then calculated loss and optimizer.


ii)Text classification using Rnn model.

Loaded the data and used rnn function to perform rnn classification and used the same steps as cnn.

iii)Text classification using Lstm.

Loaded the data and used LSTM function as shown in the pictures in the document and used the same steps as cnn.


# Workflow


The common steps involved in building the models are:
1.	Load the data from mnist datasets.
2.	Preprocess the data to make them in a sequence and reshape them.
3.	Set hyper parameters 
4.	Build the model for RNN, LSTM and CNN.
5.	Configure the model 
6.	Set the graph TensorBoard to display graphs and scalar metrics.
7.	Train the model and calculate the train accuracy and the validation accuracy.
RNN Architecture: Embedding Layer, Dropout Layer, SimpleRNN Layer, Hidden Dense Layer, Dropout Layer, Output Dense Layer
LSTM Architecture: Embedding Layer, BiDirectional LSTM Layer, Dropout Layer, Output Dense Layer
CNN Architecture: Embedding Layer, Dropout Layer, 1D Convolutional Layer, MaxPooling Layer, Hidden Dense Layer, Dropout Layer, Output Dense Layer





# Datasets

Used mnist dataset.



#parameters

•	learning_rate = 0.001
•	training_steps = 1000
•	batch_size = 128
•	display_step = 200


# Evaluation



i)using cnn

 # Introduction

1. Implement the Text classification with CNN model with new data set which is not used in 
class
2. Implement the Text classification with RNN model with new data set which 
is not used in 
class
3. Implement the Text classification with LSTM model with new data set which is not used in 
class
4. Compare results of CNN, RNN and LSTM for text classification (same data set for 3 models 
for comparison) and describe, which model is 
best for text classification based on your results


# Objectives

The main objective is to find out which classification is best for my dataset.


# Methods

i)Text classification using cnn model.
I have used mnist dataset,where I have done maxpooling layer,then I have trained parameters like learning rate,training steps e.tc and then loaded network parameters, After that wrote the code to give the input to the graph.The layers are stored with weight and bias and their after the constructed model using convolution and used softmatrix .Then calculated loss and optimizer.


ii)Text classification using Rnn model.

Loaded the data and used rnn function to perform rnn classification and used the same steps as cnn.

iii)Text classification using Lstm.

Loaded the data and used LSTM function as shown in the pictures in the document and used the same steps as cnn.


# Workflow


The common steps involved in building the models are:
1.	Load the data from mnist datasets.
2.	Preprocess the data to make them in a sequence and reshape them.
3.	Set hyper parameters 
4.	Build the model for RNN, LSTM and CNN.
5.	Configure the model 
6.	Set the graph TensorBoard to display graphs and scalar metrics.
7.	Train the model and calculate the train accuracy and the validation accuracy.
RNN Architecture: Embedding Layer, Dropout Layer, SimpleRNN Layer, Hidden Dense Layer, Dropout Layer, Output Dense Layer
LSTM Architecture: Embedding Layer, BiDirectional LSTM Layer, Dropout Layer, Output Dense Layer
CNN Architecture: Embedding Layer, Dropout Layer, 1D Convolutional Layer, MaxPooling Layer, Hidden Dense Layer, Dropout Layer, Output Dense Layer





# Datasets

Used mnist dataset.



#parameters

•	learning_rate = 0.001
•	training_steps = 1000
•	batch_size = 128
•	display_step = 200


# Evaluation



i)using cnn

 ![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machnelab3/documentation/CNN1.PNG)

![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machnelab3/documentation/CNN2.PNG)

![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machnelab3/documentation/CNN3.PNG)


 

 

 


ii)using rnn

 

 
![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machnelab3/documentation/RNN1.PNG)
 
![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machnelab3/documentation/RNN2.PNG)


![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machnelab3/documentation/RNN3.PNG)


iii)LSTM


 ![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machnelab3/documentation/LSTM1.PNG)


![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machnelab3/documentation/LSTM2.PNG)


![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machnelab3/documentation/LSTM3.PNG)
 

 
Graphs:


i)cnn
 

![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machnelab3/documentation/SLACNN.png)

ii)Rnn
![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machnelab3/documentation/SLARNN.png)



 

For steps above 1000,
![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machnelab3/documentation/SLARNN1.png)


 




iii)LSTM
![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machnelab3/documentation/SLALSTM.png)





Lstm above 1000 steps


![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/machnelab3/documentation/SLALSTM1.png)

 
# Conclusion


From my perception,CNN tends to be more efficient as it is having more accuracy and less loss.As we increase steps Lstm tends me more accurant compared to rnn to my dataset.

**# LAB ASSIGNMENT 2**

### Author
Name## -Sulochana Rani Mulpuri

Class id-31

Umkc mail-srmvb4@mail.umkc.edu

Deadline- 2/16/2018
***

**LabAssignment Tasks**

objective:To perform all the basic python operations and use sets,dictionaries,classes.

Features:

    1. Proper indentation

    2. Easy understanding

    3. Loops

    4. Usage of inbuilt keywords

**Task 1**

_Objective_:1.Consider a shop UMKC with dictionary of all book items with their prices. Write a program to find the books from the dictionary in the range given by user.  

_Input and Output:_

given input as lower range to 10 and upper range to 30 
output will be the books in the range of 10 and 30 ,i.e here it is python and c
![](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/lab2/documentation/2.PNG)



_Code snippet:_

Here, we are using dictionary d where the book name is 'key' and price is the value.And from the user the range of input is taken .For loop is used and find out the keys i.e books which are in the range specified by the user.The result key will be added to the list using append function and list is printed.

![](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/lab2/documentation/Capture.PNG)

References:
stackoverflow

**Task 2**

_Objective_:
With any given number n,  In any mobile , there is contact list. Create a list of contacts and then prompt the user to do the following:

 a)Display contact by name
 
b)Display contact by number

c)Edit contact by name

 d)Exit 

_Input and Output:_

Number of contacts : 2

Enter name sulochana

Enter number 75367484992

Enter email xczxkjxk@gmail.com

Enter name suloc

Enter number ijlks

Enter email jakhalssax

[{'name': 'sulochana', 'number': '75367484992', 'email': 'xczxkjxk@gmail.com'}, {'name': 'suloc', 'number': 'ijlks', 'email': 'jakhalssax'}]

a)Display contact by name 

b)Display contact by number 

c)Edit contact by name 

d)Exit:

 a

Enter the name: sulochana

{'name': 'sulochana', 'number': '75367484992', 'email': 'xczxkjxk@gmail.com'}

a)Display contact by name 

b)Display contact by number 

c)Edit contact by name 

d)Exit: 

c

Enter the name: sulochana

Enter the number: 62826483
[{'name': 'sulochana', 'number': 62826483, 'email': 'xczxkjxk@gmail.com'}, {'name': 'suloc', 'number': 'ijlks', 'email': 'jakhalssax'}]

a)Display contact by name 

b)Display contact by number 

c)Edit contact by name 

d)Exit:

d

Process finished with exit code 0

![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/lab2/documentation/22.PNG)
![2nd](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/lab2/documentation/23.PNG)

_Code snippet:_

I have used two lists contacts and dummy list and used a function choice where user can select choice a)Display contact by name \nb)Display contact by number \nc)Edit contact by name \nd)Exit:\n

in choice a i have used for loop to go through the contacts and print the name according to name.

in choice b i have used for loop to go through the contacts and print the name according to number.

in c i used for loop to go through the index of the contact where i want to edit my number and printed.

in d it is exit to get out.


![3rd](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/lab2/documentation/21.PNG)

References:
w3

**Task 3**

_Objective_:Write a python program to create any one of the following management systems. You can also pick one of your own. 
* I choose Student enrollment system.
* Prerequisites: Your code should have atleast five classes. 
* Your code should have _init_ constructor in all the classes 
* Your code should show inheritance atleast once Your code should have one super call Use of self is required
*  Use at least one private data member in your code. 
* Use multiple Inheritance atleast once 
* Create instances of all classes and show the relationship between them. 
* Your submission code should point out where all these things are present.


_Input and Output:_

I have created classes and followed all prerequisites and instatiated them ,first user will be prompted to enter institution which is a method of system class , and then institution name will be printed and then Enter the 
Name:sulochana

Age?21 and again Enter the Name:sulochana

Age?21 along with Enter the Roll Number:16251248 as Student class inherits the properties of person class. and as i given 
average as 75 grade is c will be printed .

![4th](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/lab2/documentation/34.PNG)

_Code snippet:_

I have created 5  classes namely system,person, student which is a inherited class from person ,gradstudent again inherited from student which shows multilevel inheritence,grades which is a multiple inheritance from system and student.I have used all the prereqs and i highlighted them and described them in the below screenshots.

![5th](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/lab2/documentation/3.PNG)

![6th](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/lab2/documentation/32.PNG)

![7th](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/lab2/documentation/33.PNG)


References:
geekforcodes

**Task 4**

_Objective_:Using Numpy create random vector of size 15 having only Integers in the range 0 -20. Write a program to find the most frequent item/value in the vector list..


_Input and Output:_
randomly it will generate vector of size 15 here 

Original array: [ 8  8 23  8 16 14 19 20  6 12  9 11  0 20 14]

Most Frequent item in the list:
8

![][https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/lab2/documentation/42.PNG]


_Code snippet:_

I have imported numpy package and using random.randint i generated random integers in the range 0-25.Used for bincount function to get value which is used to Count number of occurrences of each value in array of non-negative int  in the vector and used argmax to get the value having highest bincount which means occured more times and printed it. 

![][https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/lab2/documentation/3.PNG][https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/lab2/documentation/4.PNG](1st)


References:
w3schools


**# Deployment:** 
Code has executed in IDE pycharm environment using Python 3 language by creating folder which has all the pycharm files with .py extension

**# limitation**:version compatibility.

source code link:

https://github.com/sulochanamulpuri/python-deep-learning-labassignments/tree/master/lab2/source


**Thankyou**











































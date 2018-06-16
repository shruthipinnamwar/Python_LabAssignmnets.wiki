Welcome to the Python_LabAssignmnets wiki!

# Problem 1
### Source Code: [https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/Lab1-prblm1.py](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/Lab1-prblm1.py)
### For the password validation, Iam taking a list of special charecters and then looping each charecter in password given by user and checking the conditions given in the problem
![https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/prblm1.PNG](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/prblm1.PNG)
# Problem 3
### Source Code: [https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/Lab1-prblm3.py](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/Lab1-prblm3.py)
### To Find the triplets whose sum is zero,
### Iam taking 3 variables i,start and end
Then looping till length -2 (as we are incrementing the index otherwise we get index outbound errors)
Iterating and checking the total = 0, if yes, then appending it to result.
If total<0 then incrementing the start else decrementing the end..so that we get zero as total of the three.
![https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/prblm3.PNG](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/prblm3.PNG)

# Problem 5
### Source Code: [https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/Lab1-prblm5.py](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/Lab1-prblm5.py)
### Chose Hotel Reservation system. Created 5 classes namely(Hotel,Employee,Room,Occupants,Owner). Implemented required methos(GetOccupant Details, Get Room Details, Get Hotel Details). Implemented Init constructor for all classes. Implemented,Super call, Private Data member(for SSN Details) Inheritance as Hotel as super class to Owner.
Created Instances of all classes as well at runtime.



 

![https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/prblm5.PNG](https://github.com/shruthipinnamwar/Python_LabAssignmnets/blob/master/prblm5.PNG)


# Problem 4

### Problem: The problem was to make two lists of students for two seperate classes, then find the students attending both classes and the students who are only attending one class.

### Solution:  I started by initializing two lists of students, then I made the lists sets to make comparisons easier.

Output:
"C:\Users\Katie Williams\PycharmProjects\Lab1\venv\Scripts\python.exe" "C:/Users/Katie Williams/PycharmProjects/Lab1/Four.py"
{'Diana Prince', 'Natasha Romanov', 'Bruce Wayne'}
 are the students attending both classes

### {'Tony Stark', 'Bruce Banner', 'Clark Kent'} are the students not attending both classes



### Process finished with exit code 0

# Problem 2

### Problem:  The problem here was to take in a sentence from the user and 1) output the middle word in the sentence, 2) output the longest word iinthe sentence, and 3) to write the sentence backward.

### Solution:  I started by asking for a sentence from the user.  I then used a split fucntion to find the middle word, a for loop to find the longest word, and the extended slice syntax to output the sentence backwards.

###Output:
"C:\Users\Katie Williams\PycharmProjects\Lab1\venv\Scripts\python.exe" "C:/Users/Katie Williams/PycharmProjects/Lab1/Two.py"
Please enter your sentence: Hello world my name is Kate
The middle words are my, name
The longest word is Hello
etaK si eman ym dlrow olleH

Process finished with exit code 0

# Problem 6

### Problem: The problem was to use NumPy to create a random list of numbers then to output the number that appears the most times.

### Solution:  I used NumPy to generate a list of random numbers, then I used the NumPy function bincount() to make another list of how frequently each number in the range appeared.  I then iterated through the list to find the highest number in the list of frequencies.

#Output:
### "C:\Users\Katie Williams\PycharmProjects\Lab1\venv\Scripts\python.exe" "C:/Users/Katie 
## Williams/PycharmProjects/Lab1/Six.py"
##The list is [ 3 19 19  7  0 10  0 16  8  9  2  9  3 13 13]
The most frequent number is 19

Process finished with exit code 0



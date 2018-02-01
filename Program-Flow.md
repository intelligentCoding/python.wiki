# If/Else Program Flow
```python
name = input("Please Enter your name ")
#To change the data type of the string taken we have to convert it to INT
age = int(input("How Old are you,  {0}?".format(name)))
print(age)

#Lets use if and else program flow

if age >= 18:
    print("You are old enough to drink, Come on in!")
else:
    print("You still a baby, come back in {0} Years".format(18 - age))
```

# If/Elif/Else Program Flow
(They are better ways to do this programm, this is just an example to understand if/elif/else flow of program. 
```python
print("Please guess a Number between 1 and 10: ")
guess = int(input())

if guess < 5:
    print("Please print higher")
    guess = int(input())
    ##Now Inside this if
    if guess == 5:
        print("Well Done you have guessed it")
    else:
        print("Sorry You have not guessed correctly.")
elif guess > 5:
    print("Please guess lower")
    guess = int(input())
    if guess == 5:
        print("Well done you have guessed it")
    else:
        print("Sorry, you hvae not guessed correctly.")
else:
    print("You got it first time")
```

Advanced If/Elif/Else
```python
age = int(input("How old are you? "))
# if (age >= 16 and age <=65):
#another way to this condition
if (age <16) or (age > 65):
    print("Enjoy your free time")
else:
    print("Have a good day at work")



#use of not
age = int(input("How old are you? "))
if not(age<18):
    print("You are old enough to drink, please comeon in")
else:
    print("Please come back in {0} years Please".format(18 - age))
    
#use of in

country = "Canada"
letter = input("Guess a character in the magic word : ")

if letter in country:
    #we can also use "not in" 
    print("You have got it")
else:
    print("Nope you didn't guess a character in the magic word")
```
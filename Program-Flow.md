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
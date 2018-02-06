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
# For loop
```python
for i in range(1, 10):
    print("I is now {}".format(i))
    #Note this will only print till 9.

number = "1,2,3,4,5,6,7,8,9"
for i in range(0, len(number)):
    print(number[i],end='')

#We take numbers with "," and want to see only the numbers
#we can use the for loop with if conditino.

number3 = "1,2,3,4,5"
for i in range(0, len(number)):
    if number[i] in '12345':
        #In print() function it automatically adds \n in it and send the character to the next line
        # we can get rid of it by doing as below
        print(number[i], end='')
# By doing so it will only print numbers without coma
```
# Extended For loop
```python
for i in range(0,100,5):
    #What ,5 does it actually tells python to only take numbers after 4 indexes.
    print("I is {} ".format(i))
    #It will print every other 5th number starting from 0, not inluding the 100.

#Double for loop

for i in range(1,13):
    for j in range(1,13):
        print("%2d times %2d = %4d" %(i,j,i*j))
    print("====================")
```
# Continue/Break
```python
#Let's check the use of break.
list = ["milk", "past", "Butter","rice", "bread"]
not_allowed = ''
for item in list:
    if item == 'Butter':
        #What break does it breaks the foor loop and stops it all together.
        not_allowed = item
        continue
if not_allowed:
    print("Bro told you not to get butter.")

# If you don't have spam in the list you will get a nasty error. we need to avoid it. '
# so in that case we can just the if statment like this:
# if not_allowed == 'Butter'

for item in list:
    if item == 'Butter':
        #What break does it breaks the foor loop and stops it all together.
        not_allowed = item
        continue
if not_allowed == 'Butter':
    print("Bro told you not to get butter.")
```
# While Loop
```python
# Python provides two ways to loop through a list. For loop and while Loop
# We already know about the for loop, the while loop continues until a condition ends.

i = 0
while i < 10:
    print("I is now {}".format(i))
    i+=1


# Another way to do this
directions_togo = ["east"]

chosen_exit = ""

while chosen_exit not in directions_togo:
    chosen_exit = input("Please guess the direction you should go?")
    if chosen_exit == "quit":
        break
else:print("Now you know where to go!")
```
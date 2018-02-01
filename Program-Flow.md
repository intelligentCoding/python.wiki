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
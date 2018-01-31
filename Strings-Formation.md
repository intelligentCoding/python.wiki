```python
#In python you can not print numbers and strings together so
#age = 24
#if we print:
#print("My age is " age "Years old")
#this will give us an error.
# we need to do this:
age = 24
print("My age is" + str(age) + "Years old")

#we can also do this
print("My age is  {0} years old".format(age))

#we can also do this

print("My age is {0} years old".format(24))

#We can actually use this for several other uses.
#Here we will show what month has how many days. makes things easier.
print("""
January: {2}
Febraury: {0}
March: {2}
April: {1}
""".format(28,30,31))

#Now go back to the age example. We can do another way.
print("My age is %d years old" % age)
#Here is another way
print("My age is %d %s %d %s" % (age, "years", 6, "months"))

#let's look at the string formating using for loop

for i in range(1,12):
    print("No. %2d squared is %4d and Cubed is %4d" % (i, i**2, i**3))


#Lets do the same with replace field sytax
for i in range(1,12):
    print("No. {0:2} squared is {1:4} and Cubed is {2:4}".format(i, i**2, i**3))

```
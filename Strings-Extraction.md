```python
#we can take out individual characters from the string.

name = "Kashif Mahmood"

print(name[4])

#it's starts from the zero and 4 would be the 5th character of the string.
#we can use negative to start from the other side of the string
print(name[-1])

#we can also tell python to start at some point in the string and print specific number of characters
print(name[0:6])
#Now we tellign python to start at 6 and
print(name[6:])
#We can tell python to extract 6 character by skiping 2 characters at a time.
print(name[0:6:2])

numberstring = "1,2,3,4,5,6,7,8,9"
print(numberstring[0::2])
```
## Input
```python
opener = open("F:\Python\inputOutput\sample.txt")

# for line in opener:
#     print(line)
# # must close the file
# opener.close()

# If you want to show only the lines that have a specific word in it, then you can do this

print("=" *40)
for line in opener:
    if "jabberwock" in line.lower():
        # line.lower() enables us the compare text whether it is lower or upper case
        print(line, end='')
#     The reasone i am using end='' so it doesn't make a new line after.
# must close the file
opener.close()
print("=" *40)

with open("F:\Python\inputOutput\sample.txt") as jabber:
    for line in jabber:
        if "JAB" in line.upper():
            print(line, end='')
# This wya we do not have to close the file!

# we can also read the data from a file and convert that into a list
with open("F:\Python\inputOutput\sample.txt") as jabber:
    lines = jabber.readlines()
print("_" *40)
# This will pring only one lines.
print(lines[0])
print("_" *40)
print(lines[1])
```
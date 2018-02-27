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
## Output
```python
cities = ["Lahore", "Karachi", "Rabwah", "Islamabad"]
# benefit of using "with" is that after writing into a file we wont have to close it.
# 'w' in the open function parameters tells the compiler that we are writing into the file
with open("cities.txt", 'w') as city_file:
    for city in cities:
        print(city, file=city_file)

# Now let's read the data from the same file.
citis = []
with open("cities.txt", 'r') as city_file:
    for city in city_file:
        # by adding '\n' we get rid of the new line.
        citis.append(city.strip('\n'))
print(citis)
print("=" * 60)
for city in citis:
    print(city)
print("=" * 60)
```

# Shelving
```python
import shelve

with shelve.open("bike") as bike:
    bike["make"] = "Honda"
    bike["model"] = "250 Dream"
    bike["colour"] = "read"
    bike["engine_size"] = 250

    print(bike["engine_size"])
    print(bike["colour"])
    print("-" *40)

    # Now lets work on gettting the values from database
    for key in bike:
        print(key)
        # We can also delete certain keys
    print("-" *40)

    del bike["engine_size"]
    for key in bike:
        print(key)
print("-" *40)

```
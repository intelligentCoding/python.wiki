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
# Manipulating data with shelving
```python
import shelve
with shelve.open('ShelfTest') as fruit:
    fruit['Orange'] = "A sweet, orange, citrust fruit"
    fruit['Lemon'] = "A sour, yellow citrus fruit"
    fruit['Apple'] = "Good for making cider"
    fruit['Grape'] = "A small, sweet fuit growing in bunces"
    fruit['Lime'] = "Sour, green citrus fruit"

    print(fruit["Lemon"])
    print(fruit["Grape"])


print("=" *40)
# by using with the file closes automatically. If we want to change that we need to do this
fruit1 = shelve.open('ShelveTest2')
fruit1['Orange'] = "A sweet, orange, citrust fruit"
fruit1['Lemon'] = "A sour, yellow citrus fruit"
fruit1['Apple'] = "Good for making cider"
fruit1['Grape'] = "A small, sweet fuit growing in bunces"
fruit1['Lime'] = "Sour, green citrus fruit"

print(fruit1["Lemon"])
print(fruit1["Grape"])
# we can change the value in the database as well
for snack in fruit1:
    print(snack + ": " + fruit1[snack])
print("=" *40)
# Lets work on how to get users inpupt to show data from database
while True:
    dict_key = input("Please enter a fruit: ")
    if dict_key == "quit":
        break
    if dict_key in fruit1:
        description  = fruit1.get(dict_key)
        print(description)
    else:
        print("We don't have this fruit")
# The data we input into the files is not sorted but we can sort it while we output it
print("=====================Now we will sort the data=======================")
print("=" *100)

# We must close the file, it's our responsibility'
fruit1.close()

```
# Updating Shelves
```python
import shelve
# Updating with shelve

blt = ["bacon", "lettuce", "tamato", "bread"]
beans_on_toast = ["beans", "bread"]
scrambled_eggs = ["eggs", "butter", "milk"]
soup = ["tin of soup"]
pasta = ["pasta", "cheese"]

with shelve.open('recipes') as recipes:
    recipes["blt"] = blt
    recipes["Beans on Toast"] = beans_on_toast
    recipes["scrambled eggs"] = scrambled_eggs
    recipes["pasta"] = pasta
for snack in recipes:
    print(snack, recipes[snack])
# To oupdate the shelves we need to creat the list with update and then transfer that to the shelves.

temp_list = recipes["blt"]
temp_list.append("butter")
recipes["blt"] = temp_list

temp_list = recipes["past"]
temp_list.append("tomato")
recipes["pasta"] = temp_list

for snak in recipes:
    print(snak, recipes[snak])
```
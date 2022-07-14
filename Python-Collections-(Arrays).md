There are four collection data types in the Python programming language:

*    List is a collection which is ordered and changeable. Allows duplicate members.
*    [Tuple](https://www.w3schools.com/python/python_tuples.asp) is a collection which is ordered and unchangeable. Allows duplicate members.
*    [Set](https://www.w3schools.com/python/python_sets.asp) is a collection which is unordered, unchangeable*, and unindexed. No duplicate members.
*    [Dictionary](https://www.w3schools.com/python/python_dictionaries.asp) is a collection which is ordered** and changeable. No duplicate members.

# LIST


Examples:

```
thislist = ["apple", "banana", "cherry", "orange", "kiwi", "melon", "mango"]
print(thislist[:4])
print(thislist[2:])
print(thislist[-4:-1])

if "apple" in thislist:
  print("Yes, 'apple' is in the fruits list") 

# Change the second item:
thislist[1] = "blackcurrant"

thislist[1:3] = ["blackcurrant", "watermelon"]


thislist.insert(2, "watermelon")

thislist.append("orange")


tropical = ["mango", "pineapple", "papaya"]
thislist.extend(tropical)

thistuple = ("kiwi", "orange")
thislist.extend(thistuple) 

thislist.remove("orange") # but only one 

# Remove the second item:
thislist.pop(1)

# Remove the last item:
thislist.pop()

#The del keyword also removes the specified index:
del thislist[0]

```

# TUPLE

# SET

# DICTIONARY
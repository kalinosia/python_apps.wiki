There are four collection data types in the Python programming language:

*    List is a collection which is ordered and changeable. Allows duplicate members.
*    [Tuple](https://www.w3schools.com/python/python_tuples.asp) is a collection which is ordered and unchangeable. Allows duplicate members.
*    [Set](https://www.w3schools.com/python/python_sets.asp) is a collection which is unordered, unchangeable*, and unindexed. No duplicate members.
*    [Dictionary](https://www.w3schools.com/python/python_dictionaries.asp) is a collection which is ordered** and changeable. No duplicate members.

# LIST

<html><body>
<!--StartFragment--><h2>List Methods</h2>
<p>Python has a set of built-in methods that you can use on lists.</p>



Method | Description
-- | --
append() | Adds an element at    the end of the list
clear() | Removes all the    elements from the list
copy() | Returns a copy of the    list
count() | Returns the number of    elements with the specified value
extend() | Add the elements of a    list (or any iterable), to the end of the current list
index() | Returns the index of    the first element with the specified value
insert() | Adds an element at    the specified position
pop() | Removes the element at the    specified position
remove() | Removes the     item with the specified value
reverse() | Reverses the order    of the list
sort() | Sorts the list

<!--EndFragment-->
</body>
</html>List Methods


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


'''
The del keyword can also delete the list completely.
del thislist 
The clear() method empties the list.
thislist.clear()

'''


[print(x) for x in thislist] 

fruits = ["apple", "banana", "cherry", "kiwi", "mango"]
newlist = [x for x in fruits if "a" in x]

newlist = [x.upper() for x in fruits] 

thislist.sort()

thislist.sort(reverse = True)

#Make a copy of a list with the copy() method:
mylist = thislist.copy()

#Make a copy of a list with the list() method:
mylist = list(thislist)

#Use the extend() method to add list2 at the end of list1:
mylist.extend(lthislist)
#also can by appedn and +


```
```
def myfunc(n):
  return abs(n - 50)

thislist = [100, 50, 65, 82, 23]
thislist.sort(key = myfunc)
print(thislist)
```


Case sensitive sorting can give an unexpected result:
```
thislist = ["banana", "Orange", "Kiwi", "cherry"]
thislist.sort()
print(thislist)

thislist.sort(key = str.lower)
print(thislist)
```

>`newlist = [expression for item in iterable if condition == True]`


# TUPLE


Tuples are used to store multiple items in a single variable.

A tuple is a collection which is ordered and unchangeable.

Tuples are written with round brackets.

Tuple items are ordered, unchangeable, and allow duplicate values.

Tuple items are indexed, the first item has index [0], the second item has index [1] etc.

When we say that tuples are ordered, it means that the items have a defined order, and that order will not change.

Tuples are unchangeable, meaning that we cannot change, add or remove items after the tuple has been created.

---

One item tuple, remember the comma:
`thistuple = ("apple",)`

A tuple can contain different data types:
`tuple1 = ("abc", 34, True, 40, "male")`

Using the tuple() method to make a tuple:
`thistuple = tuple(("apple", "banana", "cherry")) # note the double round-brackets`

Convert the tuple into a list to be able to change it:
```
x = ("apple", "banana", "cherry")
y = list(x)
y[1] = "kiwi"
x = tuple(y)

print(x) 
```

**Add tuple to a tuple**!!!
```
thistuple = ("apple", "banana", "cherry")
y = ("orange",)
thistuple += y

print(thistuple)
```

> The del keyword can delete the tuple completely
 
Unpacking a tuple:
```
fruits = ("apple", "banana", "cherry")

(green, yellow, red) = fruits

print(green)
print(yellow)
print(red)
```

##### Using Asterisk*

If the number of variables is less than the number of values, you can add an * to the variable name and the values will be assigned to the variable as a list:
```
fruits = ("apple", "banana", "cherry", "strawberry", "raspberry")

(green, yellow, *red) = fruits  # (green, *yellow, red) = fruits

print(green)
print(yellow)
print(red)
```

<html><body>
<!--StartFragment-->

Method | Description
-- | --
count() | Returns the number of times a specified value occurs in a tuple
index() | Searches the tuple for a specified value and returns the position of where it was found

<!--EndFragment-->
</body>
</html>




# SET

Sets are used to store multiple items in a single variable.


A set is a collection which is unordered, unchangeable*, and unindexed.

* Note: Set items are unchangeable, but you can remove items and add new items.

Sets are written with curly brackets.

Unordered means that the items in a set do not have a defined order.

Set items can appear in a different order every time you use them, and cannot be referred to by index or key.

Sets cannot have two items with the same value.

---

Add an item to a set, using the add() method:
```
thisset = {"apple", "banana", "cherry"}

thisset.add("orange")

print(thisset) 
```

The object in the update() method does not have to be a set, it can be any iterable object (tuples, lists, dictionaries etc.).
```
thisset = {"apple", "banana", "cherry"}
mylist = ["kiwi", "orange"]

thisset.update(mylist)

print(thisset) 

```


Remove "banana" by using the remove() method:

```\thisset = {"apple", "banana", "cherry"}

thisset.remove("banana")

print(thisset) 
```

> Note: If the item to remove does not exist, remove() will raise an error.

Remove "banana" by using the discard() method:
```
thisset = {"apple", "banana", "cherry"}

thisset.discard("banana")

print(thisset) 
```
> Note: If the item to remove does not exist, discard() will NOT raise an error.

_You can also use the pop() method to remove an item, but this method will remove the last item. Remember that sets are unordered, so you will not know what item that gets removed._

The union() method returns a new set with all items from both sets:
```
set1 = {"a", "b" , "c"}
set2 = {1, 2, 3}

set3 = set1.union(set2)
print(set3) 
```

The update() method inserts the items in set2 into set1:
```
set1 = {"a", "b" , "c"}
set2 = {1, 2, 3}

set1.update(set2)
print(set1) 
```

##### Keep ONLY the Duplicates

Keep the items that exist in both set x, and set y:
```
x = {"apple", "banana", "cherry"}
y = {"google", "microsoft", "apple"}

x.intersection_update(y)

print(x) 
```

Return a set that contains the items that exist in both set x, and set y:
```
x = {"apple", "banana", "cherry"}
y = {"google", "microsoft", "apple"}

z = x.intersection(y)

print(z) 
```


##### Keep All, But NOT the Duplicates

Keep the items that are not present in both sets:
```
x = {"apple", "banana", "cherry"}
y = {"google", "microsoft", "apple"}

x.symmetric_difference_update(y)

print(x) 
```

Return a set that contains all items from both sets, except items that are present in both:
```
x = {"apple", "banana", "cherry"}
y = {"google", "microsoft", "apple"}

z = x.symmetric_difference(y)

print(z) 
```


<html><body>
<!--StartFragment-->

Method | Description
-- | --
add() | Adds an element to the    set
clear() | Removes all the    elements from the set
copy() | Returns a copy of the set
difference() | Returns a set      containing the difference between two or more sets
difference_update() | Removes the      items in this set that are also included in another, specified set
discard() | Remove the specified    item
intersection() | Returns a set,      that is the intersection of two other sets
intersection_update() | Removes the items in this set that are not present in other, specified set(s)
isdisjoint() | Returns whether      two sets have a intersection or not
issubset() | Returns whether      another set contains this set or not
issuperset() | Returns whether    this set contains another set or not
pop() | Removes an element from the    set
remove() | Removes the specified element
symmetric_difference() | Returns      a set with the symmetric differences of two sets
symmetric_difference_update() | inserts the symmetric differences from this set and another
union() | Return a set containing      the union of sets
update() | Update the set with the    union of this set and others

<!--EndFragment-->
</body>
</html>



# DICTIONARY

Dictionaries are used to store data values in key:value pairs.

A dictionary is a collection which is ordered*, changeable and do not allow duplicates.

> As of Python version 3.7, dictionaries are ordered. In Python 3.6 and earlier, dictionaries are unordered.

Dictionaries are written with curly brackets, and have keys and values

Dictionary items are ordered, changeable, and does not allow duplicates.

Dictionary items are presented in key:value pairs, and can be referred to by using the key name.


```
thisdict =	{
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964
}
x = thisdict["model"]

x = thisdict.get("model")

x = thisdict.keys() 
x = thisdict.values() 

car["color"] = "red"

x = thisdict.items() #dict_items([('brand', 'Ford'), ('model', 'Mustang'), ('year', 1964), ('color', 'red')]) 

if "model" in thisdict:
  print("Yes, 'model' is one of the keys in the thisdict dictionary") 

thisdict.update({"year": 2020}) 

thisdict.pop("model")
# del thisdict["model"]

# The del keyword can also delete the dictionary completely:

# The popitem() method removes the last inserted item (in versions before 3.7, a random item is removed instead):
thisdict.popitem()

mydict = thisdict.copy()

mydict.clear()

mydict = dict(thisdict)

for x, y in thisdict.items():
  print(x, y) 
```


Create a dictionary that contain three dictionaries:
```
myfamily = {
  "child1" : {
    "name" : "Emil",
    "year" : 2004
  },
  "child2" : {
    "name" : "Tobias",
    "year" : 2007
  },
  "child3" : {
    "name" : "Linus",
    "year" : 2011
  }
} 
```

Create three dictionaries, then create one dictionary that will contain the other three dictionaries:
```
child1 = {
  "name" : "Emil",
  "year" : 2004
}
child2 = {
  "name" : "Tobias",
  "year" : 2007
}
child3 = {
  "name" : "Linus",
  "year" : 2011
}

myfamily = {
  "child1" : child1,
  "child2" : child2,
  "child3" : child3
} 
```

<html><body>
<!--StartFragment-->

Method | Description
-- | --
clear() | Removes all the elements from the dictionary
copy() | Returns a copy of the dictionary
fromkeys() | Returns a dictionary with the specified keys and value
get() | Returns the value of the specified key
items() | Returns a list containing a tuple for each key value pair
keys() | Returns a list containing the dictionary's keys
pop() | Removes the element with the specified key
popitem() | Removes the last    inserted key-value pair
setdefault() | Returns the value of the specified key. If the key does not exist: insert the key, with the specified value
update() | Updates the dictionary with the specified key-value pairs
values() | Returns a list of all the values in the dictionary

<!--EndFragment-->
</body>
</html>Method 	Description
[clear()](https://www.w3schools.com/python/ref_dictionary_clear.asp)	Removes all the elements from the dictionary
[copy()](https://www.w3schools.com/python/ref_dictionary_copy.asp)	Returns a copy of the dictionary
[fromkeys()](https://www.w3schools.com/python/ref_dictionary_fromkeys.asp)	Returns a dictionary with the specified keys and value
[get()](https://www.w3schools.com/python/ref_dictionary_get.asp)	Returns the value of the specified key
[items()](https://www.w3schools.com/python/ref_dictionary_items.asp)	Returns a list containing a tuple for each key value pair
[keys()](https://www.w3schools.com/python/ref_dictionary_keys.asp)	Returns a list containing the dictionary's keys
[pop()](https://www.w3schools.com/python/ref_dictionary_pop.asp)	Removes the element with the specified key
[popitem()](https://www.w3schools.com/python/ref_dictionary_popitem.asp)	Removes the last inserted key-value pair
[setdefault()](https://www.w3schools.com/python/ref_dictionary_setdefault.asp)	Returns the value of the specified key. If the key does not exist: insert the key, with the specified value
[update()](https://www.w3schools.com/python/ref_dictionary_update.asp)	Updates the dictionary with the specified key-value pairs
[values()](https://www.w3schools.com/python/ref_dictionary_values.asp)	Returns a list of all the values in the dictionary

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

# DICTIONARY
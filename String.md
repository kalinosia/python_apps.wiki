
You can assign a multiline string to a variable by using three quotes:
Example

```
a = """Lorem ipsum dolor sit amet,
consectetur adipiscing elit,
sed do eiusmod tempor incididunt
ut labore et dolore magna aliqua."""
print(a) 
```
#### Python - Modify Strings

```
a = "Hello, World!"
print(a.upper())
```

The strip() method removes any whitespace from the beginning or the end:
```
a = " Hello, World! "
print(a.strip()) # returns "Hello, World!" 
```

The replace() method replaces a string with another string:
```
a = "Hello, World!"
print(a.replace("H", "J"))
```

The split() method splits the string into substrings if it finds instances of the separator:
```
a = "Hello, World!"
print(a.split(",")) # returns ['Hello', ' World!'] 
```

**NOT**
`txt = "My name is John, I am " + 36`!

Use the format() method to insert numbers into strings:
```
age = 36
txt = "My name is John, and I am {}"
print(txt.format(age))
```



## string formating

Python uses C-style string formatting to create new, formatted strings. The "%" operator is used to format a set of variables enclosed in a "tuple" (a fixed size list), together with a format string, which contains normal text together with "argument specifiers", special symbols like "%s" and "%d".

```
# This prints out "John is 23 years old."
name = "John"
age = 23
print("%s is %d years old." % (name, age))
```

Any object which is not a string can be formatted using the %s operator as well. The string which returns from the "repr" method of that object is formatted as the string. For example:

```
# This prints out: A list: [1, 2, 3]
mylist = [1,2,3]
print("A list: %s" % mylist)
```

Here are some basic argument specifiers you should know:

* %s - String (or any object with a string representation, like numbers)

* %d - Integers

* %f - Floating point numbers

* %.<number of digits>f - Floating point numbers with a fixed amount of digits to the right of the dot.

* %x/%X - Integers in hex representation (lowercase/uppercase)
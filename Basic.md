## data types
<html><body>
<!--StartFragment-->

Text Type: | str
-- | --
Numeric Types: | int, float,     complex
Sequence Types: | list, tuple,      range
Mapping Type: | dict
Set Types: | set, frozenset
Boolean Type: | bool
Binary Types: | bytes, bytearray,      memoryview
None Type: | NoneType

<!--EndFragment-->
</body>
</html>


<html><body>
<!--StartFragment-->


Example 	| Data Type 	
-- | --
x = "Hello World" 	| str 	
x = 20 	|int 	
x = 20.5 	|float 	
x = 1j 	|complex 	
x = ["apple", "banana", "cherry"] 	|list 	
x = ("apple", "banana", "cherry") 	|tuple 	
x = range(6) 	|range 	
x = {"name" : "John", "age" : 36} 	|dict 	
x = {"apple", "banana", "cherry"} 	|set 	
x = frozenset({"apple", "banana", "cherry"}) 	|frozenset 	
x = True 	|bool 	
x = b"Hello" 	|bytes 	
x = bytearray(5) 	|bytearray 	
x = memoryview(bytes(5)) 	|memoryview 	
x = None 	|NoneType 	



<!--EndFragment-->
</body>
</html>

#### Setting the Specific Data Type

If you want to specify the data type, you can use the following constructor functions:
<html><body>
<!--StartFragment-->


Example 	|Data Type 	
-- | --
x = str("Hello World") 	|str 	
x = int(20) 	|int 	
x = float(20.5) 	|float 	
x = complex(1j) 	|complex 	
x = list(("apple", "banana", "cherry")) 	|list 	
x = tuple(("apple", "banana", "cherry")) 	|tuple 	
x = range(6) 	|range 	
x = dict(name="John", age=36) 	|dict 	
x = set(("apple", "banana", "cherry")) 	|set 	
x = frozenset(("apple", "banana", "cherry")) 	|frozenset 	
x = bool(5) 	|bool 	
x = bytes(5) 	|bytes 	
x = bytearray(5) 	|bytearray 	
x = memoryview(bytes(5)) 	|memoryview 	

<!--EndFragment-->
</body>
</html>


Int to string `int(some_string)`

Int to float `float(some_int)`

String to int `str(some_int)`

...
> COMPLEX https://www.programiz.com/python-programming/methods/built-in/complex


Check datatype  `print(type(string))` -> `print(type(str))`


**Check if can be change string to int:**
```
try:
    int(strin)
    print("can be")
except ValueError:
    print("cannot")
```
 
### strings 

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







## Escape Characters
<html><body>
<!--StartFragment-->
<p>Other escape characters used in Python:</p>



Code | Result 


<table class="ws-table-all notranslate">
<tbody><tr>
  <th width="25%">Code</th>
  <th>Result</th>
  <th style="width:10%">Try it</th>
</tr>
<tr>
  <td>\'</td>
  <td>Single Quote</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_string_escape2">Try it »</a></td>
</tr>
<tr>
  <td>\\</td>
  <td>Backslash</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_string_backslash">Try it »</a></td>
</tr>
<tr>
  <td>\n</td>
  <td>New Line</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_string_newline">Try it »</a></td>
</tr>
<tr>
  <td>\r</td>
  <td>Carriage Return</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_string_r">Try it »</a></td>
</tr>
<tr>
  <td>\t</td>
  <td>Tab</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_string_t">Try it »</a></td>
</tr>
<tr>
  <td>\b</td>
  <td>Backspace</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_string_b">Try it »</a></td>
</tr>
<tr>
  <td>\f</td>
  <td>Form Feed</td>
<td></td>
</tr>
<tr>
  <td>\ooo</td>
  <td>Octal value</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_string_octal">Try it »</a></td>
</tr>
<tr>
  <td>\xhh</td>
  <td>Hex value</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_string_hex">Try it »</a></td>
</tr>
</tbody></table>

<!--EndFragment-->
</body>
</html>


## list vs array!

.... !!!!!


## Basic Operators

```
squared = 7 ** 2
cubed = 2 ** 3
print(squared)
print(cubed)
```


```
lotsofhellos = "hello" * 10
print(lotsofhellos)
```

```
even_numbers = [2,4,6,8]
odd_numbers = [1,3,5,7]

addednum=even_numbers
addednum.append(odd_numbers)

all_numbers = odd_numbers + even_numbers

print(all_numbers)
print(addednum)
```
.....

```
print([1,2,3] * 3)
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

## Random

```
import random

print(random.randrange(1, 10))
```
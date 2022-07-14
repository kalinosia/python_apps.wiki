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

**A list with strings, integers and boolean values:**
```
list1 = ["abc", 34, True, 40, "male"]
```



Get the characters from index 2 to index 4 (llo).
```
txt = "Hello World"
x = txt[2:5]
```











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

---
---
---

<p>Python divides the operators in the following groups:</p>
<ul>
	<li>Arithmetic operators</li>
	<li>Assignment operators</li>
	<li>Comparison operators</li>
	<li>Logical operators</li>
	<li>Identity operators</li>
	<li>Membership operators</li>
	<li>Bitwise operators</li>
</ul>

<hr>

<h2>Python Arithmetic Operators</h2>
<p>Arithmetic operators are used with numeric values to perform common mathematical operations:</p>

<table class="ws-table-all notranslate">
<tbody><tr>
<th style="width:25%">Operator</th>
<th style="width:35%">Name</th>
<th style="width:30%">Example</th>
<th style="width:10%">Try it</th>
</tr>
<tr>
<td>+</td>
<td>Addition</td>
<td>x + y</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_add">Try it »</a></td>
</tr>
<tr>
<td>-</td>
<td>Subtraction</td>
<td>x - y</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_sub">Try it »</a></td>
</tr>
<tr>
<td>*</td>
<td>Multiplication</td>
<td>x * y</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_mult">Try it »</a></td>
</tr>
<tr>
<td>/</td>
<td>Division</td>
<td>x / y</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_div">Try it »</a></td>
</tr>
<tr>
<td>%</td>
<td>Modulus</td>
<td>x % y</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_mod">Try it »</a></td>
</tr>
  <tr>
<td>**</td>
<td>Exponentiation</td>
<td>x ** y</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_exp">Try it »</a></td>
  </tr>
<tr>
<td>//</td>
<td>Floor division</td>
<td>x // y</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_floordiv">Try it »</a></td>
</tr>
</tbody></table>

<hr>

<h2>Python Assignment Operators</h2>

<p>Assignment operators are used to assign values to variables:</p>

<table class="ws-table-all notranslate">
<tbody><tr>
<th style="width:25%">Operator</th>
<th style="width:20%">Example</th>
<th style="width:20%">Same As</th>
<th style="width:10%">Try it</th>
</tr>
<tr>
<td>=</td>
<td>x = 5</td>
<td>x = 5</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_ass1">Try it »</a></td>
</tr>
  <tr>
<td>+=</td>
<td>x += 3</td>
<td>x = x + 3</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_ass2">Try it »</a></td>
  </tr>
  <tr>
<td>-=</td>
<td>x -= 3</td>
<td>x = x - 3</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_ass3">Try it »</a></td>
  </tr>
  <tr>
<td>*=</td>
<td>x *= 3</td>
<td>x = x * 3</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_ass4">Try it »</a></td>
  </tr>
  <tr>
<td>/=</td>
<td>x /= 3</td>
<td>x = x / 3</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_ass5">Try it »</a></td>
  </tr>
  <tr>
<td>%=</td>
<td>x %= 3</td>
<td>x = x % 3</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_ass6">Try it »</a></td>
  </tr>
  <tr>
<td>//=</td>
<td>x //= 3</td>
<td>x = x // 3</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_ass7">Try it »</a></td>
  </tr>
  <tr>
<td>**=</td>
<td>x **= 3</td>
<td>x = x ** 3</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_ass8">Try it »</a></td>
  </tr>
  <tr>
<td>&amp;=</td>
<td>x &amp;= 3</td>
<td>x = x &amp; 3</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_ass9">Try it »</a></td>
  </tr>
  <tr>
<td>|=</td>
<td>x |= 3</td>
<td>x = x | 3</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_ass10">Try it »</a></td>
  </tr>
<tr>
<td>^=</td>
<td>x ^= 3</td>
<td>x = x ^ 3</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_ass11">Try it »</a></td>
</tr>
<tr>
<td>&gt;&gt;=</td>
<td>x &gt;&gt;= 3</td>
<td>x = x &gt;&gt; 3</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_ass12">Try it »</a></td>
</tr>
<tr>
<td>&lt;&lt;=</td>
<td>x &lt;&lt;= 3</td>
<td>x = x &lt;&lt; 3</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_ass13">Try it »</a></td>
</tr>
</tbody></table>

<hr>
<div id="midcontentadcontainer" style="overflow:auto;text-align:center">
<!-- MidContent -->
<!-- <p class="adtext">Advertisement</p> -->

  <div id="adngin-mid_content-0"></div>
  
</div>
<hr>

<h2>Python Comparison Operators</h2>

<p>Comparison operators are used to compare two values:</p>

<table class="ws-table-all notranslate">
<tbody><tr>
<th style="width:25%">Operator</th>
<th style="width:35%">Name</th>
<th style="width:30%">Example</th>
<th style="width:10%">Try it</th>
</tr>
<tr>
<td>==</td>
<td>Equal</td>
<td>x == y</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_compare1">Try it »</a></td>
</tr>
<tr>
<td>!=</td>
<td>Not equal</td>
<td>x != y</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_compare2">Try it »</a></td>
</tr>
<tr>
<td>&gt;</td>
<td>Greater than</td>
<td>x &gt; y</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_compare4">Try it »</a></td>
</tr>
<tr>
<td>&lt;</td>
<td>Less than</td>
<td>x &lt; y</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_compare5">Try it »</a></td>
</tr>
  <tr>
<td>&gt;=</td>
<td>Greater than or equal to</td>
<td>x &gt;= y</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_compare6">Try it »</a></td>
  </tr>
<tr>
<td>&lt;=</td>
<td>Less than or equal to</td>
<td>x &lt;= y</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_compare7">Try it »</a></td>
</tr>
</tbody></table>

<hr>

<h2>Python Logical Operators</h2>

<p>Logical operators are used to combine conditional statements:</p>

<table class="ws-table-all notranslate">
<tbody><tr>
<th style="width:25%">Operator</th>
<th style="width:35%">Description</th>
<th style="width:30%">Example</th>
<th style="width:10%">Try it</th>
</tr>
<tr>
<td>and&nbsp;</td>
<td>Returns True if both statements are true</td>
<td>x &lt; 5 and&nbsp; x &lt; 10</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_logical1">Try it »</a></td>
</tr>
<tr>
<td>or</td>
<td>Returns True if one of the statements is true</td>
<td>x &lt; 5 or x &lt; 4</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_logical2">Try it »</a></td>
</tr>
<tr>
<td>not</td>
<td>Reverse the result, returns False if the result is true</td>
<td>not(x &lt; 5 and x &lt; 10)</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_logical3">Try it »</a></td>
</tr>
</tbody></table>

<hr>

<h2>Python Identity Operators</h2>

<p>Identity operators are used to compare the objects, not if they are equal, but if they are actually the same object, with the same memory location:</p>

<table class="ws-table-all notranslate">
<tbody><tr>
<th style="width:25%">Operator</th>
<th style="width:35%">Description</th>
<th style="width:30%">Example</th>
<th style="width:10%">Try it</th>
</tr>
<tr>
<td>is&nbsp;</td>
<td>Returns True if both variables are the same object</td>
<td>x is y</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_identity1">Try it »</a></td>
</tr>
<tr>
<td>is not</td>
<td>Returns True if both variables are not the same object</td>
<td>x is not y</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_identity2">Try it »</a></td>
</tr>
</tbody></table>

<hr>

<h2>Python Membership Operators</h2>

<p>Membership operators are used to test if a sequence is presented in an object:</p>

<table class="ws-table-all notranslate">
<tbody><tr>
<th style="width:25%">Operator</th>
<th style="width:35%">Description</th>
<th style="width:30%">Example</th>
<th style="width:10%">Try it</th>
</tr>
<tr>
<td>in&nbsp;</td>
<td>Returns True if a sequence with the specified value is present in the object</td>
<td>x in y</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_membership1">Try it »</a></td>
</tr>
<tr>
<td>not in</td>
<td>Returns True if a sequence with the specified value is not present in the 
object</td>
<td>x not in y</td>
<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="trypython.asp?filename=demo_oper_membership2">Try it »</a></td>
</tr>
</tbody></table>

<hr>

<h2>Python Bitwise Operators</h2>

<p>Bitwise operators are used to compare (binary) numbers:</p>

<table class="ws-table-all notranslate">
<tbody><tr>
<th style="width:10%">Operator</th>
<th style="width:15%">Name</th>
<th style="width:75%">Description</th>
</tr>
  <tr>
<td>&amp;&nbsp;</td>
<td>AND</td>
<td>Sets each bit to 1 if both bits are 1</td>
  </tr>
  <tr>
<td>|</td>
<td>OR</td>
<td>Sets each bit to 1 if one of two bits is 1</td>
  </tr>
  <tr>
<td>&nbsp;^</td>
<td>XOR</td>
<td>Sets each bit to 1 if only one of two bits is 1</td>
  </tr>
<tr>
<td>~&nbsp;</td>
<td>NOT</td>
<td>Inverts all the bits</td>
</tr>
<tr>
<td>&lt;&lt;</td>
<td>Zero fill left shift</td>
<td>Shift left by pushing zeros in from the right and let the leftmost bits fall 
off</td>
</tr>
<tr>
<td>&gt;&gt;</td>
<td>Signed right shift</td>
<td>Shift right by pushing copies of the leftmost bit in from the left, and let 
the rightmost bits fall off</td>
</tr>
</tbody></table>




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
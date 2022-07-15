## integer division a//b and float division a/b  

Example:
```
a=3
b=5

The result of the integer division is 3//5=0
The result of the float division is 3/5=0.6
```


## Unpack a Collection

```
fruits = ["apple", "banana", "cherry"]
x, y, z = fruits
print(x)
print(y)
print(z)
```

## The global Keyword

Normally, when you create a variable inside a function, that variable is local, and can only be used inside that function.

To create a global variable inside a function, you can use the `global` keyword.

```
x = "awesome"

def myfunc():
  global x
  x = "fantastic"
  print("Python is " + x)

myfunc()

print(x)
```

Output:
```
Python is fantastic
fantastic
```

```
x = "awesome"

def myfunc():
  #global x
  x = "fantastic"
  print("Python is " + x)

myfunc()

print(x)
```

Output:
```
Python is fantastic
awesome
```

## Negative Indexing

```
b = "Hello, World!"
print(b[-5:-2])
```

Output: 
`orl`


## Check if an object is an integer or not:
```
x = 200
print(isinstance(x, int)) 
```


## if else in one line

```
print("Yes") if 5 > 2 else print("No")
```

## while and else



Print a message once the condition is false.

```
i = 1
while i < 6:
  print(i)
  i += 1

  print("i is no longer less than 6")
```

## know how many arguments function

Arbitrary Arguments, *args

If you do not know how many arguments that will be passed into your function, add a * before the parameter name in the function definition.

This way the function will receive a tuple of arguments, and can access the items accordingly:
Example

If the number of arguments is unknown, add a * before the parameter name:
```
def my_function(*kids):
  print("The youngest child is " + kids[2])

my_function("Emil", "Tobias", "Linus") 
```



Arbitrary Keyword Arguments, **kwargs

If you do not know how many keyword arguments that will be passed into your function, add two asterisk: ** before the parameter name in the function definition.

This way the function will receive a dictionary of arguments, and can access the items accordingly:
Example

If the number of keyword arguments is unknown, add a double ** before the parameter name:
```
def my_function(**kid):
  print("His last name is " + kid["lname"])

my_function(fname = "Tobias", lname = "Refsnes") 
```

## print without newline

`print("geeks", end =" ")`
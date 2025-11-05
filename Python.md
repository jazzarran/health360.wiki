> Basic
* `python3` # python interpreter terminal<br/>
* `python3 name_of_python_file.py` # run a python file file<br/>
* `print("Hello World")`<br/>
* `print('Hello World')`<br/>
> Strings
* `name = "abra cadabra"` <br/>
* `print(name.title())` <br/>
* `print(name.upper())` <br/>
* `print(name.lower())` <br/>
* `first_name = "abra"` <br/>
* `last_name = "cadabra"` <br/>
* `print(f"{first_name.title()} {last_name.title()}")` # f-strings <br/>
* `print(f"Hello {name.title()}, How do you pronounce \"Shenanigans\"?")` # f-strings with " or '<br/>
* `print(f'Hello {name.title()}, How do you pronounce \'Shenanigans\'?')` # f-strings with " or '<br/>
* `print("Shopping List: \n\t 1. something \n\t 2. otherthing \n\t 3. someotherthing")`
* `name = "   Mr. Abra Cadabra  "` <br/>
* `print(f"Hello {name.lstrip()}!")`
* `print(f"Hello {name.rstrip()}!")`
* `print(f"Hello {name.strip()}!")`
* `print(f"Hello {name.lstrip().removeprefix("Mr.")}!")`
* `print(f"Hello {name.rstrip().removesuffix("Junior")}!")`
* `print(f"Hello {name.strip().removeprefix("Mr.").removesuffix("Junior")}!")` # whitespace after Mr.
* `print(f"Hello {name.lstrip().removeprefix("Mr.").rstrip().removesuffix("Junior").strip()}!")` 
* `# some comment` 
> Numbers
* `my_integer = 6` <br/>
* `my_float = 6.0` <br/>
* `MY_CONSTANT = 42` <br/>
* `MY_LARGE_CONSTANT_SIMPLER = 14_000_000`
* `print(my_integer/2)` # integer/integer results in a float <br/>
* `my_int_1 = 0, my_int_2 = 0, my_int_3 = 0` # multiple assignmentss in same line<br/>
> Lists
* `olympic_hosts_2000_to_2030 = ["Sydney", "Athens", "Beijing", "London", "Tokyo", "Paris"]` <br/>
* `print(olympic_hosts_2000_to_2030)` <br/>
* `print(olympic_hosts_2000_to_2030[0])` <br/>
* `print(olympic_hosts_2000_to_2030[-1])` <br/>
* `print(olympic_hosts_2000_to_2030[-2])` <br/>
* `olympic_hosts_2000_to_2030.insert(4, "Rio")` # add at a specific index <br/>
* `olympic_hosts_2000_to_2030.append("Los Angeles")`
* `olympic_hosts_2000_to_2030.append("Brisbane")`
* `del olympic_hosts_2000_to_2030[-1]` # remove by position without a handle to the remove item<br/>
* `yet_to_host_city = olympic_hosts_2000_to_2030.pop()` # pop (remove) the last one with a handle to the item<br/>
* `chinese_hosted = olympic_hosts_2000_to_2030.pop(2)` # pop (remove) by position with a handle to the item<br/>
* `olympic_hosts_2000_to_2030.remove("London")` # pop (remove) by value<br/>
* `olympic_hosts_2000_to_2030.sort()` # sort <br/>
* `olympic_hosts_2000_to_2030.sort(reverse = True)` # sort in reverse order <br/>
* `print(sorted(olympic_hosts_2000_to_2030))` # sort but changes not permanent <br/>
* `print(sorted(olympic_hosts_2000_to_2030, reverse=True))` # sort but changes not permanent <br/>
* `print(len(olympic_hosts_2000_to_2030))`
```
# Loop thru Lists.
pizzas = ["Pepperoni", "MeatLovers", "Cheese"]

for pizza in pizzas:
    print(f"I love {pizza} Pizza.")

print("\nI just love Pizzas!")

print("\nDo you have Pepperoni pizza?")
if ("Pepperoni" in pizzas):
    print("Yes")
else:
    print("No")

```
```
# Range
for value in range(1, 6):
    print(f"#: {value}")

for value in range(2, 11, 2):
    print(f"Even#: {value}")
```
```
# List + Range
my_list = list(range(1,11))
print(my_list)

print(min(my_list))
print(max(my_list))
print(sum(my_list))

# Simple flavor 
squares1=[]
for item in range(1,11):
    squares1.append(item ** 2)

print(squares1)

# List comprehension flavor
squares2 = [value ** 2 for value in range(1,11)]
print(squares2)

```
```
# Slicing operations on lists
numbers = [100, 200, 300, 400, 500, 600]
print(numbers)
print(numbers[2:4]) # prints [300, 400]
print(numbers[:4]) # prints [100, 200, 300, 400]
print(numbers[4:]) # prints [500, 600]
print(numbers[-3:]) # prints [400, 500, 600]

print("\nprinting the first 3 numbers")
for number in numbers[:3]:
    print(number)

# Make a duplicate copy of a list using slicing
list1 = ["Pizza", "Burger", "Hot Dogs"]
list2 = list1[:]
```
```
# Tuples - immutable lists
dimensions = (100, 200, 300, 400, 500, 600)
print(dimensions)
dimensions[0] = 999 # this will result in an error
dimensions = (999, 200, 300, 400, 500, 600) # can do this instead
```
> Conditional Statements
```
number1 = 111
number2 = 222

# if stmt
if (number1 > 0):
    print(f"{number1} is an integer")

# if-else stmt
if (number1 % 2 == 0):
    print(f"{number1} is even")
else:
    print(f"{number1} is odd")

# if-elif-else stmt
if (number1 == number2):
    print(f"{number1} is equal to {number2}")
elif (number1 > number2):
    print(f"{number1} is greater than {number2}")
elif (number1 < number2):
    print(f"{number1} is lesser than {number2}")

# nested if
...
```












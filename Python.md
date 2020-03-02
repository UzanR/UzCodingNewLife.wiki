## bit_length()
Return the number of bits necessary to represent an integer in binary
<pre>
n = 9 #1001
n.bit_length() = 4
</pre>

## isinstance(object, type)
Check object is type or not
<pre>
n = 9.1
isinstance(n, int) #False
</pre>

## Shorten
<pre>
temp = arr[i]
arr[i] = arr[i+1]
arr[i+1] = temp
</pre>
shorten
<pre>
arr[i],arr[i+1] = arr[i+1],arr[i]
</pre>

## String
### str.strip() - Remove leading and ending space
<pre>
str = ' hello uzanr'
str.strip()
>>> 'hello uzanr'
</pre>

### str.replace() - Remove all space
<pre>
str = ' hello uzanr'
str.replace(' ','')
>>> 'hellpuzanr'
</pre>

### str.split() - Remove deplicated spaces
<pre>
str = 'hello  uzanr'
" ".join(str.split())
>>> 'hello uzanr'
</pre>

### textwrap - split string with maxlength
<pre>
str = 'This is an example feedback'
textwrap.wrap(feedback, size, break_long_words=False)
>>> ["This is","an","example","feedback"]
</pre>

## str.maketrans
<pre>
key = "zabcdefghijklmnopqrstuvwxy"
password = "iamthebest"
table = str.maketrans("abcdefghijklmnopqrstuvwxyz", key)
return password.translate(table)
>>> "hzlsgdadrs"
</pre>

### Convert String to list unique character
<pre>
document = "Todd told Tom to trot to the timber"
list(set(document))
>>> [' ', 'T', 'b', 'd', 'e', 'h', 'i', 'l', 'm', 'o', 'r', 't']
</pre>

## Number Formatting - "FORMAT".format(number)
<pre>
|Number      |Format     |Output     |Description                                   |
|------------|-----------|-----------|----------------------------------------------|
|3.1415926   |{:.2f}     |3.14       |2 decimal places                              |
|3.1415926   |{:+.2f}	 |+3.14      |2 decimal places with sign                    |
|-1          |{:+.2f}    |-1.00      |2 decimal places with sign                    |
|2.71828     |{:.0f}	 |3          |No decimal places                             |
|5           |{:0>2d}    |05         |Pad number with zeros (left padding, width 2) |
|5           |{:x<4d}	 |5xxx       |Pad number with x’s (right padding, width 4)  |
|10          |{:x<4d}	 |10xx       |Pad number with x’s (right padding, width 4)  |
|1000000     |{:,}	 |1,000,000  |Number format with comma separator            |
|0.25	     |{:.2%}	 |25%        |Format percentage                             |
|1000000000  |{:.2e}	 |1.00e+09   |Exponent notation                             |
|13          |{:10d}	 |       13  |Right aligned (default, width 10)             |
|13          |{:<10d}	 |13         |Left aligned (width 10)                       |
|13          |{:^10d}	 |    13     |Center aligned (width 10)                     |
</pre>

## String Format
### Multiple argument
<pre>
s1 = "{0} is better than {1}".format("python","php")
>>> python is better than php
</pre>

### Name argument
<pre>
s1 = "{user} uses {lang}".format(user="UzanR", lang="Python")
>>> UzanR uses Python
</pre>

### User format as function
<pre>
myf = "My language is {lang}".format
myf(lang="python")
>>> My language is python
</pre>

## List
### Append item to list
<pre>
a = [1,2,3]
b = [4,5]
c = a.append(b)
>>> [1, 2, 3, [4, 5]]
</pre>

### Extend a list
<pre>
a = [1,2,3]
b = [4,5]
c = a.extend(b)
>>> [1, 2, 3, 4, 5]
</pre>

## Array
### odd element, even element
<pre>
arr = [1,2,3,4,5,6]
arr[0::2]
>>> [1,3,5]
arr[1::2]
>>> [2,4,6]
</pre>
<pre>
-- normal way
count = 0
for i in L:
    if count%2 == 0:
        odd.append(i)
    else:
        even.append(i)
    count += 1
</pre>
<pre>
-- using emumerate
for count, i in emuerate(L):
    if count%2 == 0:
        odd.append(i)
    else:
        even.append(i)
</pre>

### Multi-dimension array
#### Create array
<pre>
a = [[i*j for j in range(1,n+1)] for i in range(1,n+1)]
</pre>

#### Access multi-dimension array
<pre>
for arr1 in a:
    for arr2 in arr1:
        print(arr1)
</pre>

#### Access using square brackets
<pre>
for i in range(len(arr)):
    for j in range(i, len(arr[i)):
        print(arr[i][j])
</pre>

#### Append an element to the end of list
<pre>
a.append([10, 11, 12])
print(a)
</pre>

##### Extend an element in the list
<pre>
a[0].extend([10, 20, 30])
print(a)
</pre>

##### Reserve the order of list
<pre>
a[2].reverse()
print(a)
</pre>

## zip
### Passing n argument
<pre>
numbers = [1, 2, 3]
letters = ["a", "b", "c"]

zipped = zip(numbers, letters)
</pre>

### Convert to List
<pre>
print("list(zip)")
print(list(zipped))
>>> [(1,"a"), (2,"b"), (3,"c")]
</pre>

### Convert to dict
<pre>
print("dict(zip(arr1, arr2))")
print(dict(zip(numbers, letters)))
>>> {1:"a", 2:"b", 3:"c"}
</pre>

### Convert to set
<pre>
print("set(zip(arr1, arr2))")
print(set(zip(numbers, letters)))
>>> {(1,"a"), (2,"b"), (3,"c")}
</pre>

### More than 3 lists
<pre>
print([list(a) for a in zip([1,2,3], [4,5,6], [7,8,9])])
</pre>

## Map
### Syntax
map(function_to_apply, list_of_inputs)

### Sample 
<pre>
def fix(x):
    return x
result = [42, 239, 365, 50]
list(map(fix, result))
>>> [4, 23, 36, 5]
</pre>

## Filter
### Syntax
filter(func, iterable)

### Sample
<pre>
scores = [66, 90, 68, 59, 76, 65]
def is_A_student(score):
    return score > 75
over_75 = list(filter(is_A_student, scores))
>>> [76, 90]
</pre>

## Python Generator
https://www.geeksforgeeks.org/generators-in-python/

## itertools
### product() - cartesian product, equivalent to a nested for-loop
<pre>
product('ABCD', repeat = 2)
>>> AA AB AC AD BA BB BC BD CA CB CC CD DA DB DC DD
</pre>

### permutations() - r-length tuples, all possible ordering, no repeated elements
<pre>
permutations('ABCD', 2)
>>> AB AC AD BA BC BD CA CB CD DA DB DC
</pre>

### combinations() - r-length tuples, in sorted order, no repeated elements
<pre>
combinations('ABCD', 2)
>>> AB AC AD BC BD CD
</pre>

### combinations_with_replacement() - r-length tuples, in sorted order, with repeated elements
<pre>
combinations_with_replacement('ABCD', 2)
>>> AA AB AC AD BB BC BD CC CD DD
</pre>
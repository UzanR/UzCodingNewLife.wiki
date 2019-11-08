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

## Number Formatting - "FORMAT".format(number)
<pre>
|Number      |Format     |Output   |Description                |
|------------|-----------|---------|-----------                |
|3.1415926   |           |         |                           |
|3.1415926   |           |         |                           |
|-1          |           |         |                           |
|2.71828     |           |         |                           |
|5           |           |         |                           |
|5           |           |         |                           |
|5           |           |         |                           |
|5           |           |         |                           |
</pre>

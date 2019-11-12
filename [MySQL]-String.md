## FIND_IN_SET
### Syntax: FIND_IN_SET(needle, haystack)
* Return a NULL value if either needle or haystack is NULL
* Return zero if the needle is not in the haystack or the haystack is an empty string
* Return a positive integer if the needle is in the haystack
### Example
<pre>
Select FIND_IN_SET('y','x,y,z');
>>> 2
</pre>
### Usage
<pre>
select sum(price) from item_prices
where FIND_IN_SET(id, items);
</pre>

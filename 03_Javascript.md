# grep
## Filter an array (or array-like) object and return a filtered array containing only the item that satisfy a certain condition.
## Syntax
.grep(array, function, invert)
    + invert: true or false (true-return array which callback return false, false-return array which callback return true), default: false
## Example
<pre>
    $.grep([0,1,2], function(n,i){
        return n > 0;
    });

    //result
    1, 2
</pre>


# LEFT JOIN
## Syntax
<pre>
SELECT
  select_list
FROM t1
LEFT JOIN t2 ON join_condition;
</pre>

## Usage
### Find unmatch row
<pre>
select A.customer_id, B.order_id
from customer A
left join order B
on A.customer_id = B.customer_id
where order_id is null;
</pre>
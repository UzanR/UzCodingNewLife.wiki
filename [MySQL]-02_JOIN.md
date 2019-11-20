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

# Order by to sort data using a custom list
<pre>
SELECT 
    orderNumber, 
    status
FROM
    orders
ORDER BY 
    FIELD(status,
        'In Process',
        'On Hold',
        'Cancelled',
        'Resolved',
        'Disputed',
        'Shipped');
</pre>

# Correlated Subqueries
A correlated subquery has a join between the subquery and the query that contains it.
## Usage
### Find the highest paid employee in each department
<pre>
select *
from employees e1
where e1.salary = (
      select max(salary) 
      from employees e2
      where e1.department_id = e2.department_id
);
</pre>
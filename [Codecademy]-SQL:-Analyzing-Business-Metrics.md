## - Advanced Aggregates - 1

Chief among data analysis tasks is data aggregation, the grouping of data to express in summary form.

`select * from orders order by id limit 100;`

`select * from order_items order by id limit 100;`

***
## Advanced Aggregates - 2

Most dates in databases are timestamps, which have hours and minutes, as well as the year, month, and day. Timestamps look like 2015-01-05 14:34:31, while dates are the first part: 2015-01-05.

`select date(ordered_at) from orders;`

Get a Daily Count of orders from the orders table: `select date(ordered_at) from orders order by 1 limit 100;`

The order by 1 statement is a shortcut for order by date(ordered_at). The 1 refers to the first column.

***
## Advanced Aggregates - 3

We can convert timestamps to dates, we can count the Orders per Date. Generally, when we count all records in a table we run a query with the count function, as follows: `select count(1) from users;`

This will treat all rows as a single group, and return one row in the result set - the total count.

To count orders by their dates, we'll use the date and count functions and pair them with the group by clause. Together this will count the records in the table, grouped by date.

For example, to see the user records counted by the date created, we use the date and count functions and group by clause as follows: `select date(created_at), count(1) from users group by date(created_at);`

Use the date and count functions and group by clause to count and group the orders by the dates they were ordered_at: `select date(ordered_at), count(1) from orders group by 1 order by 1;`

***
## Advanced Aggregates - 4

How much money is being made from orders each day?

First, instead of using count(1) to count the rows per date, we'll use round(sum(amount_paid), 2) to add up the revenue per date. Complete the query by adding revenue per date.

Second, we need to join in the order_items table because that table has an amount_paid column representing revenue. Complete the query by adding a join clause where orders.id = order_items.order_id.

`select date(ordered_at), round(sum(amount_paid), 2) from orders join order_items on orders.id = order_items.order_id group by 1 order by 1;`

Note that the round function rounds decimals to digits, based on the number passed in. Here, round(..., 2) rounds the sum paid to two digits.

Filter the result to the daily revenue of orders of kale smoothies: `select date(ordered_at), round(sum(amount_paid), 2) from orders join order_items on orders.id = order_items.order_id where name = 'kale-smoothie' group by 1 order by 1;`

***
## Advanced Aggregates - 5

No new code.

***
## Advanced Aggregates - 6

To get a percent of revenue that each item represents, we need to know the total revenue of each item. We will later divide the per-item total with the overall total revenue.

The following query groups and sum the products by price to get the total revenue for each item: 
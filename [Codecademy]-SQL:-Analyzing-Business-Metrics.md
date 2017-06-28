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

```
select date(ordered_at),
round(sum(amount_paid), 2)
from orders join order_items on orders.id = order_items.order_id
group by 1
order by 1;
```

Note that the round function rounds decimals to digits, based on the number passed in. Here, round(..., 2) rounds the sum paid to two digits.

Filter the result to the daily revenue of orders of kale smoothies.

```
select date(ordered_at),
round(sum(amount_paid), 2)
from orders join order_items on orders.id = order_items.order_id
where name = 'kale-smoothie'
group by 1
order by 1;
```

***
## Advanced Aggregates - 5

No new code.

***
## Advanced Aggregates - 6

To get a percent of revenue that each item represents, we need to know the total revenue of each item. We will later divide the per-item total with the overall total revenue.

The following query groups and sum the products by price to get the total revenue for each item.

```
select name, round(sum(amount_paid), 2)
from order_items
group by name
order by 2 desc;
```

***
## Advanced Aggregates - 7

A subquery can perform complicated calculations and create filtered or aggregate tables on the fly.

Subqueries are useful when you want to perform an aggregate outside the context of the current query. This will let us calculate the overall total and per-item total at the same time.

```
select name, round(sum(amount_paid) / (select sum(amount_paid) from order-items) * 100.0, 2)
as pct
from order_items
group by name
order by 2 desc;
```

We now have the perfect or revenue each product represents.

Here order by 2 desc sorts by the second column (the percent) to show the products in order of their contribution to revenue.

***
## Advanced Aggregates - 8

No new code.

***
## Advanced Aggregates - 9

Let's look at purchases by category. Since our order_items table does not include categories already, we'll need to make some!

Previously we've been using group by with a column (like order_items.name) or a function (like date(orders.ordered_at)).

We can also use group by with expressions. In this case a case statement is just when we need to build our own categories. case statements are similar to if/else in other languages.

Here's the basic structure of a case statement:

```
case {condition}
 when {value1} then {result1}
 when {value2} then {result2}
 else {result 3}
end
```

```
select
  case name
    when 'kale-smoothie'    then 'smoothie'
    when 'banana-smoothie'  then 'smoothie'
    when 'orange-juice'     then 'drink'
    when 'soda'             then 'drink'
    when 'blt'              then 'sandwich'
    when 'grilled-cheese'   then 'sandwich'
    when 'tikka-masala'     then 'dinner'
    when 'chicken-parm'     then 'dinner'
    else 'other'
  end as category, round(1.0 * sum(amount_paid) /
    (select sum(amount_paid) from order_items) * 100, 2) as pct
from order_items
group by 1
order by 2 desc;
```

Here 1.0 * is a shortcut to ensure the database represents the percent as a decimal.

***
## Advanced Aggregates - 10

No new code.

***
## Advanced Aggregates - 11

While we do know that kale smoothies (and drinks overall) are not driving a lot of revenue, we don't know why. A big part of data analysis is implementing your own metrics to get information out of the piles of data in your database.

In our case, the reason could be that no one likes kale, but it could be something else entirely. To find out, we'll create a metric called reorder rate and see how that compares to the other products.

We'll define reorder rate as the ratio of the total number of orders to the number of people making those orders. A lower ratio means most of the orders are reorders. A higher ratio means more of the orders are first purchases.

Counting the total orders per product is straightforward. We count the distinct order_ids in the order_items table.

Now we need the number of people making these orders.

To get that information, we need to join in the orders table and count unique values in the delivered_to field, and sort by the reorder_rate.

```
select name, round(1.0 * count(distinct order_id) / count(distinct orders.delivered_to), 2) as reorder_rate
from order_items
 join orders on
  orders.id = order_items.order_id
group by 1
order by 2 desc;
```

***
## Advanced Aggregates - 12

We learned that while smoothies are not making a lot of money, they have a very high reorder rate. That means these smoothie customers are strong repeat customers.

Instead of recommending smoothies be taken off the menu, we should talk to the smoothie customers and see what they like so much about these smoothies. There could be an opportunity here to expand the product line.

Data aggregation is the grouping of data in summary form.

Daily count is the count of orders in a day.

Daily revenue count is the revenue on orders per day.

Product sum is the total revenue of a product.

Subqueries can be used to perform complicated calculations and create filtered or aggregate tables on the fly.

Reorder rate is the ratio of the total number of orders to the number of people making orders.

***
## Common Metrics - 1

KPIs - Key Performance Indicators (daily revenue, DAU[daily active users], ARPU[average revenue per user], and retention)

Select from purchases table:
```
select *
from purchases
order by id
limit 10;
```

***
## Common Metrics - 2

Daily revenue is simply the sum of money made per day. To get close to daily revenue, we calculate the daily sum of the prices in the purchases table.

```
select
 date(created_at)
 round(sum(price), 2)
from purchases
group by 1
order by 1;
```

***
## Common Metrics - 3

Exclude refunds:
```
select
 date(created_at),
 round(sum(price), 2) as daily_rev
from purchases
where refunded_at is not null
group by 1
order by 1;
```

***
## Common Metrics - 4

DAU is defined as the number of unique players seen in-game each day. It's important to not double count users who played multiple times, so we'll use distinct in our count function. Likewise, Weekly Active Users (WAU) and Monthly Active Users (MAU) are in the same family.

```
select
 date(created_at),
 count(distinct user_id) as dau
from gameplays
group by 1
order by 1;
```

***
## Common Metrics - 5

Previously we calculated DAU only per day, so the output we wanted was [date, dau_count]. Now we want DAU per platform making the desired output [date, platform, dau_count].

```
select
 date(created_at),
 platform,
 count(distinct user_id) as dau
from gameplays
group by 1, 2
order by 1, 2;
```

***
## Common Metrics - 6

The next KPI we'll look at is daily ARPPU - Average Revenue Per Purchasing User. This metric shows if the average amount of money spent by purchasers is going up over time.

Daily ARPPU is defined as the sum of revenue divided by the number of purchasers per day.

To get the daily ARPPU, we need to divide the daily revenue by the number of purchasers:
```
select
 date(created_at),
 round(sum(price) / count(distinct user_id), 2) as arppu
from purchases
where refunded_at is null
group by 1
order by 1;
```

***
## Common Metrics - 7

The more popular cousin to daily ARPPU is daily ARPU, Average Revenue Per User. ARPU measures the average amount of money we're getting across all players whether or not they've purchased.

***
## Common Metrics - 8

Daily ARPU is defined as revenue divided by the number of players, per-day. To get that, we need to calculate the daily revenue and daily active users separately, and then join them on their dates.

One way to easily create and organize temporary results in a query is with CTEs, Common Table Expressions, also known as with clauses. The with clauses make it easy to define and use reults in a more organized way than subqueries.

```
with {subquery_name} as (
 {subquery_body}
)
select ...
from {subquery_name}
where ...
```

```
with daily_revenue as (
 select
  date(created_at) as dt,
  round(sum(price), 2) as rev
 from purchases
 where refunded_at is null
 group by 1
)
select * from daily revenue order by dt;
```

***
## Common Metrics - 9

```
with daily_revenue as (
 select
  date(created_at) as dt,
  round(sum(price), 2) as rev
 from purchases
 where refunded_at is null
 group by 1
),
daily_players as (
 select
  date(created_at) as dt,
  count(distinct user_id) as players
 from gameplays
 group by 1
)
select
 daily_revenue.dt,
 daily_revenue.rev / daily_players.players
from daily_revenue
 join daily_players using (dt);
```

In the final select statement, daily_revenue.dt represents the date, while daily_revenue.rev / daily_players.players is the daily revenue divided by the number of players that day. In full, it represents how much the company is making per player, per day.

***
## Common Metrics - 10

In our previous query, we used using instead of on in the join clause, this is a special case join:
```
from daily_revenue
 join daily_players using (dt);
```

When the columns to join have the same name in both tables you can use using instead of on. Our use of the using keyword is in this case equivalent to this clause:
```
from daily_revenue
 join daily_players on
  daily_revenue.dt = daily_players.dt;
```

***
## Common Metrics - 11

Finding our what percent of players are returning to play the next day, this KPI is called 1 Day Retention.

Retention can be defined many different ways, but we'll stick to the most basic definition. For all players on Day N, we'll consider them retained if they came back to play again on Day N+1.

This will let us track whether or not our game is getting "stickier" over time. The stickier our game, the more days players will spend in-game. And more time in-game means more opportunities to monetize and grow the business.

***
## Common Metrics - 12

By using a self-join, we can make multiple gameplays available on the same row of results. This will enable us to calculate retention.

The power of self-join comes from joining every row to every other row. This makes it possible to compare values from two different rows in the new result set. In our case, we'll compare rows that are one date apart from each user.

```
select
 date(g1.created_at) as dt,
 g1.user_id
from gameplays as g1
 join gameplays as g2 on
  g1.user_id = g2.user_id
order by 1
limit 100;
```

***
## Common Metrics - 13

1 day retention is defined as the number of players who returns the next day divided by the number of original players, per day.

```
select
 date(g1.created_at) as dt,
 g1.user_id,
 g2.user_id
from gameplays as g1
 join gameplays as g2 on
  g1.user_id = g2.user_id
  and date(g1.created_at) = 
  date(datetime(g2.created_at, '-1 day'))
order by 1
limit 100;
```

This means "only join rows where the date in g1 is one less than the date in g2", which makes it possible to see if users have returned.

The query above won't return meaningful results because we're using an inner join. This type of join requires that the condition be met for all rows, effectively limited our selection to only the users that have returned.

Instead, we want to use a left join, this way, all rows in g1 are preserved, leaving nulls in the rows from g2 where users did not return the next day.

```
select
 date(g1.created_at) as dt,
 round(100 * count(distinct g2.user_id) /
  count(distinct g1.user_id)) as retention
from gameplays as g1
 left join gameplays as g2 on
  g1.user_id = g2.user_id
  and date(g1.created_at) = date(datetime(g2.created_at, '-1 day'))
group by 1
order by 1
limit 100;
```

***
## Common Metrics - 14

Key Performance Indicators are high level health metrics for a business.

Daily Revenue is the sum of money made per day.

Daily Active Users are the number of unique users seen per day.

Daily Average Revenue Per Purchasing User (ARPPU) is the average amount of money spent by purchasers each day.

Daily Average Revenue Per User (ARPU) is the average amount of money across all users.

1 Day Retention is defined as the number of players from Day N who came back to play again on Day N+1.

***
## [Back to top](https://github.com/SamLegros/developmentNotes/wiki/%5BCodecademy%5D-SQL:-Analyzing-Business-Metrics#--advanced-aggregates---1)
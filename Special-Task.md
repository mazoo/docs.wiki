## Query
```SQL
select month_id, -- i had to put month as the time stamp makes my eyes bleed :)
       year_id,
       reporting_period_start,
       reporting_period_end,
       reported_revenue,
       MRR

from (select month_id,
             year_id,
             reporting_period_start,
             reporting_period_end,
             count(distinct id),                                        -- this is the number of active accounts for the period
             sum(daily_value)                      as reported_revenue, -- recognized revenue as the service has been delivered
             avg(daily_value),
             sum(daily_value) / count(distinct id) as MRR               -- recognized revenue divided by active accounts

      from (
               select i.id,
                      supply_date_start,
                      supply_date_end,
                      plan,
                      amount,
                      cal_dt,
                      year_id,
                      month_id,
                      reporting_period_start,
                      reporting_period_end,
                      EXTRACT(MONTH from supply_date_start)                                                        as starting_month, -- the first month of the invoice
                      ((UNIX_TIMESTAMP(supply_date_end) - UNIX_TIMESTAMP(supply_date_start)) / 3600 /
                       24)                                                                                         as billing_days,
                      amount / ((UNIX_TIMESTAMP(supply_date_end) - UNIX_TIMESTAMP(supply_date_start)) / 3600 /
                                24)                                                                                as daily_value
               from invoice as i
                        inner join cal as c
                        inner join rep_periods as r

               where
-- i.id in ( 1,2) and									
                       cal_dt > i.supply_date_start
                 and cal_dt <= i.supply_date_end
-- and month_id in (1,2)		
                 and cal_dt >= reporting_period_start
                 and cal_dt < reporting_period_end
               group by 1, 2, 3, 4, 5, 6, 7, 8, 9, 10
           ) as tbl
      group by 1, 2, 3, 4) as tbl1
```
## Output
Output as a file [here](../blob/master/output.csv).
```
+----------+---------+------------------------+----------------------+------------------+------------+
| month_id | year_id | reporting_period_start | reporting_period_end | reported_revenue | MRR        |
+----------+---------+------------------------+----------------------+------------------+------------+
|        1 |    2019 | 2019-01-01 00:00:00    | 2019-02-01 00:00:00  |          11.2435 | 2.24870000 |
|        2 |    2019 | 2019-02-01 00:00:00    | 2019-03-01 00:00:00  |         138.4888 | 4.94602857 |
|        3 |    2019 | 2019-03-01 00:00:00    | 2019-04-01 00:00:00  |         577.9994 | 6.14892979 |
|        4 |    2019 | 2019-04-01 00:00:00    | 2019-05-01 00:00:00  |        1425.4421 | 6.01452363 |
|        5 |    2019 | 2019-05-01 00:00:00    | 2019-06-01 00:00:00  |        3120.7639 | 6.61178792 |
|        6 |    2019 | 2019-06-01 00:00:00    | 2019-07-01 00:00:00  |        5551.1736 | 6.66407395 |
|        7 |    2019 | 2019-07-01 00:00:00    | 2019-08-01 00:00:00  |        9071.3749 | 6.99412097 |
|        8 |    2019 | 2019-08-01 00:00:00    | 2019-09-01 00:00:00  |       14400.2379 | 7.21816436 |
|        9 |    2019 | 2019-09-01 00:00:00    | 2019-10-01 00:00:00  |       20066.6008 | 7.22079914 |
|       10 |    2019 | 2019-10-01 00:00:00    | 2019-11-01 00:00:00  |       28423.2134 | 7.50546961 |
|       11 |    2019 | 2019-11-01 00:00:00    | 2019-12-01 00:00:00  |       38185.5072 | 7.42908700 |
|       12 |    2019 | 2019-12-01 00:00:00    | 2020-01-01 00:00:00  |       51237.5419 | 7.71069103 |
+----------+---------+------------------------+----------------------+------------------+------------+
12 rows in set (9.502 sec)
```
The data comes from [here](../blob/master/special-task-create-insert.sql).
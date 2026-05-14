# question 1 answers


## problem 1
```
SELECT player_id, MIN(event_date) as first_login FROM Activity
group by player_id;
```
---
## problem 2
```
SELECT d.name  as Department , e.name as Employee ,e.salary as Salary FROM Employee as e INNER JOIN Department as d ON e.departmentId  = d.id
WHERE e.salary = (SELECT MAX(salary) FROM Employee WHERE departmentId  =  e.departmentId);
```
---
## problem 3
```
SELECT c.name  as Customers FROM Customers as c WHERE NOT EXISTS (SELECT * FROM Orders as o WHERE c.id=o.customerId);
```
---
## problem 4
```
SELECT w1.id FROM Weather w1 join Weather w2 ON DATEDIFF(w1.recordDate ,w2.recordDate )=1 WHERE w1.temperature >w2.temperature ;
```
---
## problem 5
```
with actionamount as( SELECT  user_id,count(action) as totalcount FROM Confirmations
GROUP BY (user_id)
),
confirmedamount as(
SELECT  user_id,count(action) as confirmationcount FROM Confirmations
where action='confirmed'
GROUP BY user_id
)
SELECT s.user_id,ifnull(round(confirmationcount/totalcount,2),0) as confirmation_rate FROM Signups as s left join actionamount as a ON s.user_id = a.user_id
left join confirmedamount as c ON s.user_id=c.user_id;
```
---
## problem 6
```
SELECT case when grade < 8 then null else name end,grade,marks FROM students as s join grades as g
on s.marks>=g.min_mark AND s.marks<=g.max_mark

ORDER BY grade DESC,
case when grade >= 8 then name end asc 
,
case when grade < 8 then marks end asc

```
---

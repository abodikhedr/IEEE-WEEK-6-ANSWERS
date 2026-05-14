# database joins

## EXAMPLE
**Customers**
| c_id | c_name | city        |
|------|--------|-------------|
| 1    | John   | New York    |
| 2    | Bob    | Los Angeles |
| 3    | Alice  | Chicago     |
| 4    | Tom    | New York    |
| 5    | Emily  | Boston      |

**Stores**
| s_id | s_name  | city     |
|------|---------|----------|
| 101  | Store 1 | New York |
| 102  | Store 2 | Chicago  |
| 103  | Store 3 | New York |
| 104  | Store 4 | Miami    |
| 105  | Store 5 | Chicago  |

---
## 1. inner join
inner join givwes you the results that exits in both tables at the same time

### SELECT  * FROM customers c INNER JOIN stores s ON c.city = s.city

### the output will be 
| c_id | c_name | city     | s_id | s_name  | city     |
|------|--------|----------|------|---------|----------|
| 1    | John   | New York | 101  | Store 1 | New York |
| 1    | John   | New York | 103  | Store 3 | New York |
| 3    | Alice  | Chicago  | 102  | Store 2 | Chicago  |
| 3    | Alice  | Chicago  | 105  | Store 5 | Chicago  |
| 4    | Tom    | New York | 101  | Store 1 | New York |
| 4    | Tom    | New York | 103  | Store 3 | New York |

---
## 2. outer join

there are 3 types of outer join

1. left outer joinn
the result will be all the left table plus the shared results

2. right outer join
the result will be all the right table plus the shared results

3. full outer join
the result will be the two tables plus the shared results

### Example of a left outer join

SELECT  * FROM customers c LEFT OUTER JOIN stores s ON c.city = s.city
| c_id | c_name | city        | s_id   | s_name | city   |
|------|--------|-------------|--------|--------|--------|
| 1    | John   | New York    | 101    | Store 1 | New York |
| 1    | John   | New York    | 103    | Store 3 | New York |
| 3    | Alice  | Chicago     | 102    | Store 2 | Chicago  |
| 3    | Alice  | Chicago     | 105    | Store 5 | Chicago  |
| 4    | Tom    | New York    | 101    | Store 1 | New York |
| 4    | Tom    | New York    | 103    | Store 3 | New York |
| 2    | Bob    | Los Angeles | NULL   | NULL    | NULL     |
| 5    | Emily  | Boston      | NULL   | NULL    | NULL     |

the null values are for the rest of the left table that dont have a value in the right table


same will go with the right outer join and full outer join

## 3. semi joim

SELECT * FROM customers c WHERE c.city IN  (SELECT s.city FROM stores s)

or

SELECT * FROM customers c WHERE EXISTS (SELECT * FROM stores s WHERE s.city = c.city)

| c_id | c_name | city     |
|------|--------|----------|
| 1    | John   | New York |
| 3    | Alice  | Chicago  |
| 4    | Tom    | New York |

## 3. antisemi joim

SELECT * FROM customers c WHERE c.city NOT IN  (SELECT s.city FROM stores s)

or

SELECT * FROM customers c WHERE NOT EXISTS (SELECT * FROM stores s WHERE s.city = c.city)

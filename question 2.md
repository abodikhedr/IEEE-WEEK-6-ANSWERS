# question 2 anwers

## 1. Find the average price of cars in the dataset.
```
 SELECT avg(price) FROM cars
```
average price of cars = 18555

---
## 2. Calculate the number of cars with leather interior that are cheaper than $1400.
```
SELECT COUNT("Leather interior") FROM cars WHERE "Leather interior"='Yes' and Price<1400;
```
cars with leather interior and are cheaper than 1400 = 2532 car

---
## 3. Get the maximum price of Toyota cars produced in 2011.
```
 SELECT MAX(price) FROM cars WHERE Manufacturer = 'TOYOTA' and "Prod. year"=2011;

```
max price of Toyota cars from 2011 = 54882

---

## 4. Sort the car manufacturers according to the average price of their cars descendingly.
```
SELECT Manufacturer,ROUND(AVG(price),2) FROM cars GROUP BY (Manufacturer) ORDER BY AVG(price) DESC LIMIT 5;
```
| Manufacturer | AVG(price)  |
|--------------|-------------|
| LAMBORGHINI  | 872946.0    |
| BENTLEY      | 197574.5    |
| OPEL         | 73305.62    |
| FERRARI      | 66955.5     |
| LAND ROVER   | 54053.49    |

---
## 5. Find the average price of cars in the dataset.
```
WITH jeepcount as ( SELECT count("Fuel type") AS 'total' FROM cars WHERE Category='Jeep')
,jeeppetrolcount as ( SELECT count("Fuel type") as 'petrolcount' FROM cars WHERE Category='Jeep' AND "Fuel type"='Petrol')
 SELECT ROUND(petrolcount*100/total,2) FROM jeepcount,jeeppetrolcount;

```

the percentage of cars that use petrol fuel only among cars with category Jeep = 47%

---
## 6. Find the cheapest car(s) in the dataset. (If multiple cars have the same lowest price, return all of them.)
```
 sqlite> SELECT ID,price,Manufacturer,Model FROM cars WHERE price= (SELECT MIN(price) FROM cars);
```
| ID       | Price | Manufacturer | Model   |
|----------|-------|--------------|---------|
| 45765530 | 1     | OPEL         | Astra   |
| 45772201 | 1     | CHEVROLET    | Lacetti |
---
## 7. Find the percentage of Toyota cars that are above the average price of all cars.
```
with allcars as (SELECT COUNT(ID) as 'total' FROM cars)
  SELECT ROUND(COUNT(c.ID)*100/total,2) FROM cars as c,allcars WHERE Manufacturer='TOYOTA' AND Price > (SELECT AVG(price) FROM cars);

```
 the percentage of Toyota cars that are above the average price of all cars = 5%




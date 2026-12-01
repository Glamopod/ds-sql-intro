# At the Vet

*Note: This markdown files contains the questions as well as the expected outputs of the queries you need to run in order to answer them.*

You are assisting a vet clinic in making sense of their data. Their data is in two tables. And they need you tu perform the following analytics:



1. How many pets, how many owners? Hint: [COUNT()](https://www.postgresql.org/docs/8.2/functions-aggregate.html)

Expected output pets:
```sql
SELECT COUNT(*) FROM pets;
```
![expected output pets](../assets/1.1_Pets.png)
Expected output owners:
```sql
SELECT COUNT(*) FROM owners;
```
![expected output pets](../assets/1.1_Owners.png)

2. What are the most and least common pet names? Hint: [ORDER BY](https://www.postgresql.org/docs/8.1/queries-order.html)

Expected Output most common name:
```sql
SELECT name, COUNT(*) AS count
FROM pets
GROUP BY name
ORDER BY count DESC, name
LIMIT 1;
```
![expected output most common name](../assets/1.2_Petname_most_common.png)
Expected Output least common name:
```sql
SELECT name, COUNT(*) AS count
FROM pets
GROUP BY name
HAVING COUNT(*) = 1
ORDER BY name;
```
![expected output least common name](../assets/1.2_Petname_least_common.png)

3. What kind of pets do we have? Hint: [DISTINCT](https://www.postgresql.org/docs/9.5/sql-select.html)
```sql
SELECT DISTINCT kind
FROM pets;
```
   
Expected output:
![expected output pet type](../assets/1.3_Pet_type.png)

4. What is the gender balance across pets and species? Hint: [GROUP BY](https://www.postgresql.org/docs/9.4/tutorial-agg.html)

Expected output gender balance pets:
```sql
SELECT gender, COUNT(*) AS count
FROM pets
GROUP BY gender;
```
![expected output gender balance pets](../assets/1.4_gender_pets.png)
Expected output gender balance pets by kind:
```sql
SELECT kind, gender, COUNT(*) AS count
FROM pets
GROUP BY gender, kind;
```
![expected output gender balance pets by kind](../assets/1.4_gender_pet_type.png)

5. What is the average age of the pets? Hint: [AVG()](https://www.postgresql.org/docs/9.4/tutorial-agg.html)

Expected output:
```sql
SELECT AVG(age) AS avg_age
FROM pets;
```
![expected output average age](../assets/1.5_avg_age.png)

6. How many owners have more than one pet? Hint: [GROUP BY HAVING]
```sql
SELECT COUNT(*) AS owners_with_multiple_pets
FROM (
    SELECT ownerid
    FROM pets
    GROUP BY ownerid
    HAVING COUNT(*) > 1
) AS multi_pet_owners;
```
(https://www.postgresql.org/docs/9.4/tutorial-agg.html)

Expected output: 
![expected output owner of more pets](../assets/1.6_owner_more_pets.png)

7. Do the owners that have more than one pet have the same kind of pet. [ARRAY_AGG]
```sql
SELECT ARRAY_AGG(kind) AS pet_list, ownerid
FROM pets
GROUP BY ownerid
HAVING COUNT(*) > 1;
```
(https://www.postgresqltutorial.com/postgresql-aggregate-functions/postgresql-array_agg/)

Expected output (one possible approach): 
![expected output](../assets/1.7_different_kinds_per_owner.png)

8. Do owners name their pets after themselves? If so, who are they? Find their names! Hint: [INNER JOIN]
```sql
SELECT o.name AS owner_name, p.name AS pet_name
FROM owners AS o
INNER JOIN pets AS p ON p.ownerid = o.ownerid
WHERE o.name = p.name;
```
(https://www.postgresql.org/docs/8.3/tutorial-join.html)

Expected output: 
![expected output same name](../assets/1.8_same_name.png)

9.  Extract the information of pet names and owners side-by-side! Hint: [FULL JOIN]
```sql
SELECT o.name AS owner_name,
       p.name AS pet_name,
       COALESCE(p.ownerid, o.ownerid) AS ownerid
FROM owners AS o
FULL JOIN pets AS p ON p.ownerid = o.ownerid
ORDER BY ownerid;
```
(https://www.postgresql.org/docs/8.3/tutorial-join.html)

Expected output (only first rows shown):
![expected output](../assets/1.9_information_side_by_side.png)

10.  What are the cities with the largest amount (top 3) of pets? Hint: [INNER JOIN]
```sql
SELECT o.city, COUNT(p.petid) AS num_pets
FROM owners AS o
INNER JOIN pets AS p ON p.ownerid = o.ownerid
GROUP BY o.city
ORDER BY num_pets DESC
LIMIT 3;
```
(https://www.postgresql.org/docs/8.3/tutorial-join.html)

Expected output: 
![expected output cities with most pets](../assets/1.10_cities_most_pets.png)


## Let's look at some of the procedures those pets had.

1. Combine the tables with the procedure history and the procedure details. You might have to join tables based on more than one column... Hint: Consider ALL petid's
```sql
SELECT *
FROM procedurehistory AS ph
LEFT JOIN proceduredetails AS pd
  ON ph.proceduretype = pd.proceduretype
 AND ph.proceduresubcode = pd.proceduresubcode;
```

Expected output (one possible approach):
![expected output](../assets/2.1_matching_tables.png)

2. What pets didn't get rabies vaccination? Hint: [LEFT JOIN](https://www.postgresql.org/docs/8.3/tutorial-join.html), [ARRAY_AGG()](https://www.postgresql.org/docs/8.2/functions-aggregate.html) and [ALL()](https://www.postgresql.org/docs/9.1/functions-comparisons.html).
```sql
SELECT ph.petid
FROM procedurehistory AS ph
LEFT JOIN proceduredetails AS pd
  ON ph.proceduretype = pd.proceduretype
 AND ph.proceduresubcode = pd.proceduresubcode
GROUP BY ph.petid
HAVING 'Rabies' <> ALL(ARRAY_AGG(pd.description));
```
Expected output (first part): 
![expected output](../assets/2.2_no_rabies.png)

3. What is the most prevalent type of surgery? Hint: [IS NOT NULL](https://www.postgresql.org/docs/8.3/functions-comparison.html)

```sql
SELECT pd.description, COUNT(*) AS count
FROM procedurehistory AS ph
LEFT JOIN proceduredetails AS pd
  ON ph.proceduretype = pd.proceduretype
 AND ph.proceduresubcode = pd.proceduresubcode
WHERE pd.proceduretype = 'GENERAL SURGERIES'
  AND pd.description IS NOT NULL
GROUP BY pd.description
ORDER BY count DESC
LIMIT 1;
```
Expected output: 
![expected output](../assets/2.3_prevalent_surgery.png)

4. What owner spent the most on their pet and how much was it? Hint: [SUM()](https://www.postgresql.org/docs/8.2/functions-aggregate.html)

```sql
SELECT o.name AS owner_name,
       o.ownerid,
       SUM(pd.price) AS spending
FROM owners AS o
JOIN pets AS p ON p.ownerid = o.ownerid
JOIN procedurehistory AS ph ON ph.petid = p.petid
LEFT JOIN proceduredetails AS pd
  ON pd.proceduretype = ph.proceduretype
 AND pd.proceduresubcode = ph.proceduresubcode
GROUP BY o.ownerid, o.name
ORDER BY spending DESC
LIMIT 1;
```

Expected output: 
![expected output](../assets/2.4_most_spent.png)

5. Look at the data and ask yourself what more questions one could ask!

Here are some example questions and queries:

**Which pet has had the most procedures?**
```sql
SELECT p.petid,
       p.name AS pet_name,
       COUNT(ph.petid) AS procedure_count
FROM pets AS p
JOIN procedurehistory AS ph ON ph.petid = p.petid
GROUP BY p.petid, p.name
ORDER BY procedure_count DESC
LIMIT 1;
```

**Which owners have the most pets?**
```sql
WITH owner_pet_counts AS (
    SELECT o.ownerid,
           o.name AS owner_name,
           COUNT(p.petid) AS pet_count
    FROM owners AS o
    LEFT JOIN pets AS p ON p.ownerid = o.ownerid
    GROUP BY o.ownerid, o.name
)
SELECT ownerid, owner_name, pet_count
FROM owner_pet_counts
WHERE pet_count = (SELECT MAX(pet_count) FROM owner_pet_counts)
ORDER BY ownerid;
```

**What is the average age of pets by kind?**
```sql
SELECT kind,
       ROUND(AVG(age), 2) AS average_age
FROM pets
GROUP BY kind
ORDER BY kind;
```

**Which procedure has the highest total cost?**
```sql
SELECT pd.proceduretype,
       pd.proceduresubcode,
       pd.description,
       SUM(pd.price) AS total_cost
FROM procedurehistory AS ph
JOIN proceduredetails AS pd
  ON pd.proceduretype = ph.proceduretype
 AND pd.proceduresubcode = ph.proceduresubcode
GROUP BY pd.proceduretype, pd.proceduresubcode, pd.description
ORDER BY total_cost DESC
LIMIT 1;
```

**Which pets have no procedure history?**
```sql
SELECT p.petid, p.name AS pet_name
FROM pets AS p
LEFT JOIN procedurehistory AS ph ON ph.petid = p.petid
WHERE ph.petid IS NULL
ORDER BY p.petid;
```

**Which cities have the highest average spending per pet?**
```sql
WITH pet_spending AS (
    SELECT p.petid,
           p.ownerid,
           COALESCE(SUM(pd.price), 0) AS total_spending
    FROM pets AS p
    LEFT JOIN procedurehistory AS ph ON ph.petid = p.petid
    LEFT JOIN proceduredetails AS pd
      ON pd.proceduretype = ph.proceduretype
     AND pd.proceduresubcode = ph.proceduresubcode
    GROUP BY p.petid, p.ownerid
)
SELECT o.city,
       ROUND(AVG(ps.total_spending), 2) AS average_spending_per_pet
FROM pet_spending AS ps
JOIN owners AS o ON o.ownerid = ps.ownerid
GROUP BY o.city
ORDER BY average_spending_per_pet DESC;
```

**Are rabies vaccinations equally common across cats, dogs, and parrots?**
```sql
SELECT p.kind,
       COUNT(DISTINCT CASE
           WHEN pd.description = 'Rabies' THEN p.petid
       END) AS vaccinated_pets,
       COUNT(DISTINCT p.petid) AS total_pets,
       ROUND(
           100.0 * COUNT(DISTINCT CASE
               WHEN pd.description = 'Rabies' THEN p.petid
           END) / NULLIF(COUNT(DISTINCT p.petid), 0),
           1
       ) AS vaccination_percentage
FROM pets AS p
LEFT JOIN procedurehistory AS ph ON ph.petid = p.petid
LEFT JOIN proceduredetails AS pd
  ON pd.proceduretype = ph.proceduretype
 AND pd.proceduresubcode = ph.proceduresubcode
GROUP BY p.kind
ORDER BY p.kind;
```

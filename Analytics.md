## Grab percentages of budget items compared to total budget (pie chart)
### Expenses in Budget
```sql
SELECT
    B.budget_item_id,
    B.item_name,
    B.budget_amount,
    (B.budget_amount / T.total) AS percentage,
    T.total
FROM 
    budget AS B,
    (SELECT 
         SUM(budget_amount) AS total
     FROM 
         budget 
     WHERE 
         year = 2017 AND /* Input field */
         semester = 'Fall' AND /* Input field */
         item_type = 0
    ) AS T
WHERE
    /*B.year = date_part('year',current_date) AND*/
    /* Year and Semester should be selectable on the front end side */
    B.year = 2017 AND /* Input field */
    B.semester = 'Fall' AND /* Input field */
    B.item_type = 0
```

### Revenues in Budget
```sql
SELECT
    B.budget_item_id,
    B.item_name,
    B.budget_amount,
    (B.budget_amount / T.total) AS percentage,
    T.total
FROM 
    budget AS B,
    (SELECT 
         SUM(budget_amount) AS total
     FROM 
         budget 
     WHERE 
         year = 2017 AND /* Input field */
         semester = 'Fall' AND /* Input field */
         item_type = 1
    ) AS T
WHERE
    /*B.year = date_part('year',current_date) AND*/
    /* Year and Semester should be selectable on the front end side */
    B.year = 2017 AND /* Input field */
    B.semester = 'Fall' AND /* Input field */
    B.item_type = 1
```

## Number of Active, Inactive, Nationally Inactive, Alumni members (bar graph)
```sql
SELECT 
    *
FROM
    (SELECT COUNT(*) AS active_count FROM member M WHERE M.status = 1) AS A,
    (SELECT COUNT(*) AS inactive_count FROM member M WHERE M.status = 2) AS I,
    (SELECT COUNT(*) AS nat_inactive_count FROM member M WHERE M.status = 3) AS NI,
    (SELECT COUNT(*) AS alumni_count FROM member M WHERE M.status = 4) AS AL
```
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
    MS.status_name,
    COUNT(M.status) 
FROM 
    member M,
    member_status MS
WHERE
    MS.status_id = M.status
GROUP BY
    M.status, MS.status_name
ORDER BY
    MS.status_name
```

## Number of each Event DAS/fellowshipt/etc. (bar graph)
```sql
SELECT
    P.name,
    COUNT(*) 
FROM 
    events E,
    point_type P
WHERE
    E.point_type = P.type_id
GROUP BY
    E.point_type, P.name
ORDER BY
    /*COUNT(*) DESC*/
    P.name
```

## Most popular merch items by number of orders (top 5?) (bar graph)
```sql
SELECT
    M.item_name,
    M.price,
    M.semester,
    M.year,
    count
FROM
    merch M
JOIN (
    SELECT
        MO.merch_id,
        COUNT(*)
    FROM
        merch_order MO,
        merch M
    WHERE
        M.merch_id = MO.merch_id
    GROUP BY
        MO.merch_id
    ORDER BY
        COUNT(*) DESC
) AS SUB ON SUB.merch_id = M.merch_id
LIMIT(5) /* Could insert any number (possibly make this selectable) */
```

## Averages of Yes, No, Abstain in votingResults (round 1, 2, 3, or all) (line/pie chart)
### Average of each round
```sql
SELECT
    roundNum,
    TRUNC(AVG(yes), 2) AS avg_yes,
    TRUNC(AVG(no), 2) AS avg_no,
    TRUNC(AVG(abstain), 2) AS avg_abstain
FROM 
    votingResults VR
GROUP BY
    VR.roundNum
```
### Average of all rounds
```sql
SELECT
    TRUNC(AVG(yes), 2) AS avg_yes,
    TRUNC(AVG(no), 2) AS avg_no,
    TRUNC(AVG(abstain), 2) AS avg_abstain
FROM
    votingResults VR
```
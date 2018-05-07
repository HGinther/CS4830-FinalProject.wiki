## 10. All member points grouped by student_id and then point type (name, point_type, num_of_point per type)
```sql
SELECT 
    m.student_id, 
    m.last_name, 
    m.first_name, 
    PT.name,
    sub.sum AS num_of_points
FROM 
    member AS m,
    ( 
        SELECT 
            ea.student_id, 
            p.type_id, 
            SUM(e.num_of_points)
        FROM 
            events AS e, 
            event_attendance AS ea, 
            point_type AS p
        WHERE 
            e.event_id = ea.event_id AND 
            ea.point_type = p.type_id
        GROUP BY (ea.student_id, p.type_id)
    ) AS sub,
    point_type PT
WHERE 
    m.student_id = sub.student_id AND
    PT.type_id = sub.type_id
ORDER BY (M.student_id)
;
```
## 11. All members with chair positions
```sql
SELECT 
    M.first_name, 
    M.last_name, 
    CP.position_name
FROM 
    member M, 
    chairPosition CP
WHERE 
    M.student_id = CP.student_id
ORDER BY (CP.position_id)
;
```
## 12. All payment plans for each member
```sql
SELECT 
    MD.student_id, 
    M.last_name, 
    M.first_name, 
    DP.last_amount_paid, 
    DP.next_amount_due, 
    DP.last_payment_date, 
    DP.next_payment_date 
FROM 
    memberDues AS MD, 
    dues_paymentPlan AS DP, 
    member AS M
WHERE 
    MD.dues_id = DP.dues_id AND 
    M.student_id = MD.student_id
;
```
## 13. All Merch orders that have not yet been completed
```sql
SELECT 
    M.first_name, 
    M.last_name, 
    Mch.item_name, 
    Mch.price
FROM 
    member M, 
    merch Mch, 
    merch_order MO
WHERE 
    M.student_id = MO.student_id AND 
    Mch.merch_id = MO.merch_id AND 
    MO.completed = false
;
```
## 14. Print out a family with roster
```sql
SELECT 
    M.student_id,
    M.pawprint,
    M.first_name,
    M.last_name,
    F.family_id,
    F.family_name
FROM 
    member M, 
    familyTree_roster FTR,
    family F
WHERE 
    M.student_id = FTR.student_id AND 
    FTR.family_id = F.family_id AND
    FTR.family_id = 2
;
```
## 15. Number of members that attended each event
```sql
SELECT 
    E.event_id,
    P.name,
    E.title,
    SUB.count
FROM
    (
        SELECT
            EA.event_id, 
            count(EA.student_id)  
        FROM 
            event_attendance EA,
            events E
        WHERE
            E.event_id = EA.event_id
        GROUP BY EA.event_id
    ) AS SUB,
    events E,
    point_type P
WHERE
    E.event_id = SUB.event_id AND
    E.point_type = P.type_id AND
    date_part('year', E.event_date) = date_part('year', current_date) AND
    E.semester = 'Spring'
;
```
## 16. Display budget info for specific chair
```sql
SELECT
    CP.position_name,
    B.budget_amount,
    TE.totalexpenses,
    TR.totalrevenues,
    (B.budget_amount - (
        CASE 
            WHEN TE.totalexpenses IS NULL THEN 0
            ELSE TE.totalexpenses
        END
        +
        CASE 
            WHEN TR.totalrevenues IS NULL THEN 0
            ELSE TR.totalrevenues
        END 
    )) AS BudgetRemaining
FROM
    budget B,
    budget_register BR,
    chairPosition CP,
    (
        SELECT
            SUM(transaction_amount) AS TotalRevenues
        FROM
            budget_register BR,
            budget B
        WHERE 
            BR.transaction_type = 1 AND /* Revenues */ 
            BR.budget_item_id = B.budget_item_id AND
            date_part('year',BR.transaction_date) = date_part('year',current_date) AND
            B.semester = 'Spring' AND
            BR.chairposition = 16
    ) AS TR,
    (
        SELECT
            SUM(transaction_amount) AS TotalExpenses
        FROM
            budget_register BR,
            budget B
        WHERE 
            BR.transaction_type = 0 AND /* Expense */ 
            BR.budget_item_id = B.budget_item_id AND
            date_part('year',BR.transaction_date) = date_part('year',current_date) AND
            B.semester = 'Spring' AND
            BR.chairposition = 16
    ) AS TE
WHERE
    B.budget_item_id = BR.budget_item_id AND
    B.year = date_part('year', current_date) AND
    B.semester = 'Spring' AND
    BR.chairposition = CP.position_id AND
    BR.chairposition = 16
LIMIT(1)
/* LIMIT(1) is because GROUP BY would be too expensive of a command and the sub queries make it so that each transaction 
    has its own entry so the same information is just repeated multiple times
*/
;
```
## 17. Display class rosters
```sql
SELECT
    CR.student_id,
    M.first_name,
    M.last_name,
    C.class_name, 
    C.semester, 
    C.year 
FROM 
    classes C,
    class_roster CR,
    member M
WHERE
    M.student_id = CR.student_id AND
    C.class_id = CR.class_id AND
    C.class_id = 2
;
```
## 18. All upcoming events for a specific point_type/chairPosition
```sql
SELECT
    E.event_id,
    E.title,
    PT.name AS point_type,
    E.num_of_points,
    E.event_date
FROM
    events E,
    point_type PT
WHERE
    E.point_type = PT.type_id AND
    E.event_date >= current_date AND 
    /*E.position_id = 16*/
    E.point_type = 1
;
```
## 19. Most Active Member (the member with the most points) (Top 5 to see more)
```sql
SELECT
    M.student_id,
    M.first_name,
    M.last_name,
    MA.num_of_points
FROM
    member M,
    (
        SELECT 
            m.student_id, 
            SUM(sub.sum) AS num_of_points
        FROM 
            member AS m,
            ( 
                SELECT 
                    ea.student_id, 
                    p.type_id, 
                    SUM(e.num_of_points)
                FROM 
                    events AS e, 
                    event_attendance AS ea, 
                    point_type AS p
                WHERE 
                    e.event_id = ea.event_id AND 
                    ea.point_type = p.type_id
                GROUP BY (ea.student_id, p.type_id)
            ) AS sub,
            point_type PT
        WHERE 
            m.student_id = sub.student_id AND
            PT.type_id = sub.type_id
        GROUP BY (M.student_id)
        ORDER BY (num_of_points) DESC
        LIMIT(5)
    ) AS MA
WHERE
    MA.student_id = M.student_id
;
```
## 20. All potential members (Roster of potential members)
```sql
SELECT 
    PR.student_id,
    PR.pawprint,
    PR.first_name,
    PR.last_name,
    PR.email_address
FROM
    potential_roster PR
;
```
## 21. All Potential Members that passed a specific Round (got more than 50% yes)
```sql
WITH percentage AS (
    SELECT
        VR.student_id,
        VR.roundNum,
        round((VR.yes::decimal  / (VR.yes + VR.no + VR.abstain)::decimal), 2) * 100 AS yes_percentage
    FROM
        votingResults VR
)
SELECT
    VR.roundNum,
    VR.student_id,
    M.first_name,
    M.last_name,
    P.yes_percentage
FROM
    votingResults VR,
    percentage P,
    member M
WHERE
    M.student_id = VR.student_id AND
    P.student_id = VR.student_id AND
    P.roundNum = VR.roundNum AND
    /* roundNum and yes_percentage selections should be user inputed */
    VR.roundNum = 1 AND
    P.yes_percentage >= 50
;
```
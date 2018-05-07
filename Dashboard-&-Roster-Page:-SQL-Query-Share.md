## 1. ALL Member info based on id
```
%%sql
SELECT 
    M.student_id,
    M.pawprint,
    M.first_name,
    M.last_name,
    M.birthday,
    M.chapter_book_number,
    MS.status_name,
    MA.street_address,
    MA.city,
    MA.state,
    MA.zip_code,
    MC.email_address,
    MC.phone_number
FROM 
    member_status MS,
    member M
LEFT JOIN member_address MA ON M.student_id = MA.student_id
LEFT JOIN member_contact MC ON M.student_id = MC.student_id
WHERE 
    M.student_id = 1 AND /* Sub in student id where number is */
    M.status = MS.status_id
;
```

## 2. memberDues for member based on id
```
%%sql
SELECT 
    MD.amount_owed,
    MD.amount_paid,
    MD.payment_method,
    MD.notes
FROM 
    member M
    LEFT JOIN memberDues MD ON M.student_id = MD.student_id
WHERE
    M.student_id = 1
;
```

## 3. member_paymentPlan for member based on id
```
%%sql
SELECT 
    DPP.last_amount_paid,
    DPP.last_payment_date,
    DPP.next_amount_due,
    DPP.next_payment_date
FROM 
    member M,
    memberDues MD
    LEFT JOIN dues_paymentPlan DPP ON MD.dues_id = DPP.dues_id
WHERE
    M.student_id = 81 AND
    M.student_id = MD.student_id
;
```

## 4. All member points based on id
```
%%sql
SELECT 
    PT.name AS point_type,
    SUM(E.num_of_points) AS num_of_points,
    COUNT(*) AS num_of_events_attended
FROM
    member M,
    events E,
    event_attendance EA,
    point_type PT
WHERE
    M.student_id = 1 AND
    M.student_id = EA.student_id AND
    EA.event_id = E.event_id AND
    E.point_type = PT.type_id
GROUP BY
    E.point_type, PT.name
;
```

## 5. All member emergency contact info
```
%%sql
SELECT 
    EC.last_name,
    EC.first_name,
    EC.email_address,
    EC.phone_number,
    EC.backup_phone_number,
    EC.street_address,
    EC.city,
    EC.state,
    EC.zip_code,
    EC.primary_healthcare_provider,
    EC.blood_type,
    EC.medical_conditions,
    EC.medical_conditions,
    EC.medications,
    EC.allergies
FROM
    member M
    LEFT JOIN emergencyContact EC ON M.student_id = EC.student_id
WHERE
    M.student_id = 100
;
```

## 6. All merch orders for member based on id
```
%%sql
SELECT 
    MCH.item_name,
    MCH.price,
    MO.quantity,
    (MCH.price * MO.quantity) AS total_amount_due,
    MO.payment_due_date,
    MO.delivery_date
FROM 
    member M
    LEFT JOIN merch_order MO ON M.student_id = MO.student_id
    LEFT JOIN merch MCH ON MO.merch_id = MCH.merch_id
WHERE 
    M.student_id = 1 AND 
    MO.completed = false
;
```

## All sports teams for member based on id
#### 7. Active sports teams by member based on id
```
%%sql
SELECT 
    RS.sport_name,
    RST.team_name,
    RST.day_of_week,
    RS.semester,
    RS.start_date,
    RS.end_date,
    current_date
FROM
    member M,
    team_roster TR,
    recSports_teams RST,
    recSports RS
WHERE
    M.student_id = 1 AND
    M.student_id = TR.student_id AND
    TR.team_id = RST.team_id AND 
    RST.sport_id = RS.sport_id AND
    RS.end_date >= current_date
;
```

#### 8. Old sports teams by member based on id
```
%%sql
SELECT 
    RS.sport_name,
    RST.team_name,
    RST.day_of_week,
    RS.semester,
    RS.start_date,
    RS.end_date,
    current_date
FROM
    member M,
    team_roster TR,
    recSports_teams RST,
    recSports RS
WHERE
    M.student_id = 1 AND
    M.student_id = TR.student_id AND
    TR.team_id = RST.team_id AND 
    RST.sport_id = RS.sport_id AND
    RS.end_date <= current_date
;
```

## Roster Page Query
#### 9. Grab all members and basic contact information
```
%%sql
SELECT 
    M.pawprint,
    M.first_name,
    M.last_name,
    MC.email_address,
    MC.phone_number
FROM 
    member M
    LEFT JOIN member_contact MC ON M.student_id = MC.student_id
;
```
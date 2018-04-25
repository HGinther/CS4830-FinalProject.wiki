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
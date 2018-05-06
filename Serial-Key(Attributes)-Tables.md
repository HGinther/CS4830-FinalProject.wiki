## Tables with Serial Primary Keys (names of tables)
* memberDues
```sql
INSERT INTO memberDues(student_id,amount_owed,amount_paid,payment_method,notes) VALUES ...
```
* family
```sql
INSERT INTO family(family_name,founding_date) VALUES ...
```
* recSports
```sql
INSERT INTO recSports(sport_name,semester,start_date,end_date) VALUES ...
```
* recSports_teams 
```sql
INSERT INTO recSports_teams(sport_id,team_name,day_of_week) VALUES ...
```
* merch
```sql
INSERT INTO merch(item_name,price,semester,year) VALUES ...
```
* budget
```sql
INSERT INTO budget(item_name,item_type,budget_amount,semester,year) VALUES ...
```
* budget_register
```sql
INSERT INTO budget_register(budget_item_id,chairposition,transaction_type,transaction_amount,transaction_date,method,notes) VALUES ...
```
* events
```sql
INSERT INTO events(position_id,point_type,num_of_points,title,event_date,semester) VALUES ...
```
* classes
```sql
INSERT INTO classes(class_name,semester,year) VALUES ...
```
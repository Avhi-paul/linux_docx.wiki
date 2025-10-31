# How to rename the column name or change the column name.
## select employee_id as empno,first_name as "First Name", last_name as "Last Name",salary as "Monthly Salary", department_id as deptno from employees;


# How to get annual salary of each employee.
## select employee_id,first_name, last_name,salary "Monthly Salary",salary*12 "Yearly Salary", department_id deptno from employees;

# How to get first_name and last_name as Full name or combine first_name and last_name into a Single Full name.
## select employee_id,first_name || ' ' || last_name "Full Name", salary,department_id from employees;

# How to get the records of those employees who is earning more than 10000.
## select employee_id,first_name, last_name,job_id,salary,department_id from employees where salary > 10000;

# How to get those employees who is getting exact 10000.
## select employee_id,first_name, last_name,job_id,salary,department_id from employees where salary = 10000;

# How to get those employees who is getting 10000 or more 10000.
## select employee_id,first_name, last_name,job_id,salary,department_id from employees where salary >=10000;

# Display those employees who are earning 10000 or more and they are working in department no 80.
## select employee_id,first_name, last_name,job_id,salary,department_id from employees where salary >=10000 and department_id =80;

# Display those employees who are working department_id 80 and 50.
## select employee_id,first_name, last_name,job_id,salary,department_id from employees where department_id =80 or department_id = 50;
## select employee_id,first_name, last_name,job_id,salary,department_id from employees where department_id in (50,80);


# Display those employees who are getting salary between 8000 to 10000.
##  select employee_id,first_name, last_name,job_id,salary,department_id from employees where salary between 8000 and 10000;

# Display those employees details whose first_name is Peter.
## select employee_id,first_name, last_name,job_id,salary,department_id from employees where first_name like 'Peter';

# Display those employees whose first_name starts with P.
## select employee_id,first_name, last_name,job_id,salary,department_id from employees where first_name like 'P%';

# Display those employees whose first_name contains 'e' in the 2nd place.
## select employee_id,first_name, last_name,job_id,salary,department_id from employees where first_name like '_e%';

# Display those employees whose name contained 'e' as a 2nd position and 'e' as a 2nd last position.
## select employee_id,first_name, last_name,job_id,salary,department_id from employees where first_name like '_e%e_';

# Display those employees who are earning more than 10000 and who are either working department 50 or 80.
## select employee_id,first_name, last_name,job_id,salary,department_id from employees where salary >=10000 and (department_id =50 or department_id=80);
## select employee_id,first_name, last_name,job_id,salary,department_id from employees where salary >=10000 and department_id in (50,80);

# Display those employees whose salary more than 10000 and who are either working department 50 or 80. and sort it in the alphabetical order.
## select employee_id,first_name, last_name,job_id,salary,department_id from employees where salary >=10000 and department_id in (50,80) order by first_name; By default the result is displaying in the ascending order.


# Display those employees whose salary more than 10000 and who are either working department 50 or 80. and sort it in the alphabetical order(descending).
## select employee_id,first_name, last_name,job_id,salary,department_id from employees where salary >=10000 and department_id in (50,80) order by first_name desc;


# Display those employees whose salary more than 10000 and who are either working department 50 or 80. and sort it in the alphabetical order(If it is mentioning in the ascending order).
## select employee_id,first_name, last_name,job_id,salary,department_id from employees where salary >=10000 and department_id in (50,80) order by first_name asc;

# Display those records where name is in ascending order and their salary is in descending order.
## select employee_id,first_name, last_name,job_id,salary,department_id from employees order by first_name asc, salary desc;
Select all columns from the EMPLOYEES table.
select * from employees;

Retrieve the first and last names of all employees.
select first_name "first Name", last_name "last Name" from employees;

Show all employees whose salary greater then 4000 or less then 14000. 
select first_name, last_name, salary from employees where salary > 4000 or salary < 14000;

List employees whose salary is greater than 5000.
select * from employees where salary > 5000;

Find employees who work in department 90.
select first_name ||' '||last_name "Name", department_id from employees where department_id = 90;

Display employees whose job_id is 'MAN'. 
select * from employees where job_id = 'MAN';

List employees without department . 
select * from employees where department_id is null;

Show employees with a commission percentage
 select first_name, last_name, commission_pct from employees where commission_pct is not null;

Get employees without a manager. 
 select first_name, last_name from employees where manager_id is null;

Retrieve employee names and salaries, PF 10% of salary, HRA 12% of Salary and Total 
Salary = Salary +HRA-PF. 
select first_name, last_name, salary*0.10 "PF", salary*0.12 "HRA", salary+salary*0.12-salary*.10 "total_salary" from employees;

Select the employees whose last name start with ‘L’. 
select first_name, last_name from employees where last_name like 'L%';

Select job IDs from employees table.
select jon_id from employees table;

Find the employees in department 50. 
 select first_name, last_name from employees where department_id = 50;

List employees with first names starting with 'A'. 
select first_name, last_name from employees where first_name like 'A%';

Find employees whose names contain the letter 'e'. 



Display employees having First Name start with ‘P’ and working in department 80.
 selet first_name, last_name, department_id from employees where first_name like 'P%' and department_id = 80;

Show the full name (first + last name) of each employee. 
 select first_name||' '|| last_name from employees where department_id = 50;

List employees where the salary is between 3000 and 6000. 
select first_name, last_name, salary from employees where salary>=3000 and salary<=6000;


# MYSQL-ASSIGNMENT-1
CREATE database EMPLOYEE;
USE EMPLOYEE;
CREATE TABLE DEPARTMENT (DEPARTMENT_ID INT PRIMARY KEY auto_increment,Department_Name varchar(100) unique not null);
CREATE TABLE LOCATION (LOCATION_ID INT PRIMARY KEY auto_increment,LOCATION varchar(30) unique not null);
CREATE TABLE EMPLOYEES (EMPLOYEE_ID INT PRIMARY KEY auto_increment,
EMPLOYEE_NAME varchar(50) not null,
GENDER ENUM('M','F'),AGE INT,HIRE_DATE date,
DESIGNATION varchar(100),SALARY DECIMAL(10,2),
DEPARTMENT_ID INT ,FOREIGN KEY (DEPARTMENT_ID) REFERENCES department(DEPARTMENT_ID),LOCATION_ID INT ,FOREIGN KEY(LOCATION_ID) REFERENCES location (LOCATION_ID));
SELECT * FROM EMPLOYEES;

-- DDL COMMANDS:
ALTER table employees add EMAIL_ID varchar(50) unique;
ALTER table employees modify DESIGNATION text ;
ALTER table employees drop  column age;
ALTER table employees rename  column HIRE_DATE to Date_of_joining ;

rename table department to Department_info ;
rename table location to Locations ;

truncate table employees;
drop table employees;
drop database employee;


------- recreating the same table :

CREATE database EMPLOYEE;
USE EMPLOYEE;
CREATE TABLE DEPARTMENT (DEPARTMENT_ID INT PRIMARY KEY auto_increment,Department_Name varchar(100) unique not null);
CREATE TABLE LOCATION (LOCATION_ID INT PRIMARY KEY unique auto_increment,LOCATION varchar(30) unique not null);

CREATE TABLE EMPLOYEES (EMPLOYEE_ID INT PRIMARY KEY  auto_increment,
EMPLOYEE_NAME varchar(50) not null ,
GENDER ENUM('M','F'),AGE INT check (age>=18),HIRE_DATE date default(current_date()),
DESIGNATION varchar(100),SALARY DECIMAL(10,2),
DEPARTMENT_ID INT ,FOREIGN KEY (DEPARTMENT_ID) REFERENCES department(DEPARTMENT_ID),
LOCATION_ID INT ,FOREIGN KEY(LOCATION_ID) REFERENCES location (LOCATION_ID));

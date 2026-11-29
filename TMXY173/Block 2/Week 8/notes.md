
# 8.4 The benefits of normalisation
Normalisation allows fata to be efficiently organised inot tables, unecessary repetition has been eliminated, think of it as for example where rather than having a single-table flat database where all the students informations stored - whether that would be post code, the courses athat they are enrolled into, and much more
        -> And furthermore in addition to it - it solves the problem of where lets say you have the students with the same name but they are enrolled with different courses; this is why students are assigned different student ID numbers and etcetra

    Flat database is inadequate because:
                 - it contains data about more than one entity
                 - it attempts to capture the relationship between entities

# 8.5 Views
What is a view - a virtual table in a **relational database** that can be queried. It can hide complex database from many tables or hide/show data depending on the task
In Model view controller, it the part that displays the information to users

- It uses a query to combine data from one or more table to produce a virtual table - which then can be quered by the user(user - views - vritual table - user again)


* Example 1 - limiting access to critical information i.e. personal information such as address and phone number, those things are blurred out / hidden in college database - as the professor would only be interested / want the names of the students on their course that they are enrolled into - going back to the first line about personal inofrmation

* Increasing security. Views can be designed to be read only, essentially have users see the data but can't modifiy or alter it this permission is only granted towards a more seniority role within the university admissions / administration teams

* allowing data from multiple tables to be displayed alongside one another, hiding the compplexity of the underlying database

**While database views also have a couple drawbacks**

- accessing data through views tend to be slower - performance issue
- 



# 8.6 Database management systems

**DBMS - Database management systems** is a software that hosts the database which users and other applications interact with
    - it can be viewed as creating single services such as Microsoft Access, through to systems such as IMS and oracle database servers which can perform thousands of simultaneious queriers across multiple databases disritbuted around the world.

    Exmaples of this would be described on job advertisements incluing
        Microsoft access, Oracle, IBM DB2, SQL server, and MYSQL.

        ![alt text](image.png)
# Short Response: SQL Basics

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is a database? Why do we use one instead of storing data in a JavaScript array on your server?

**Your answer:**

---

A database is a structured place to store and manage data so it can be easily queried, updated, and shared. We don’t use a JavaScript array on the server because arrays are temporary, slow with large data, can’t safely handle multiple users, and don’t enforce rules or support advanced queries.

## Question 2

A primary key is a column or combination of columns that uniquely identifies each row in a table. Every table needs a primary key to ensure that each record can be uniquely referenced and to prevent duplicate entries. It also helps maintain data integrity and allows other tables to create relationships using foreign keys. Without a primary key, it would be difficult to reliably update, delete, or link specific records.
**Your answer:**

---

A primary key is a column (or set of columns) that uniquely identifies each row in a table. Every table needs one to ensure that each record can be uniquely referenced, prevent duplicates, and maintain data integrity.

## Question 3

In one sentence, describe what this query does in plain English:

```sql
SELECT * FROM books WHERE genre = 'fiction' ORDER BY year DESC LIMIT 5;
```

Aim for something like: _"It returns the 5 most recently published fiction books."_

**Your answer:**

---

It returns all columns for books in the fiction genre, sorts them from newest to oldest by year, and limits the results to the five most recent books.

## Question 4

Why is it dangerous to run `DELETE FROM books` without a `WHERE` clause? What does it actually do?

**Your answer:**

---

Running DELETE FROM books without a WHERE clause is very dangerous because it removes every row in the table. This means all the data in the books table would be permanently erased. There is no way to undo this action unless you have a backup. Accidental deletion like this can cause major problems for applications that rely on the data. Therefore, it is important to always use a WHERE clause to target only the rows you want to delete.

## Question 5

What is the difference between `ORDER BY` and `LIMIT`? Could you use one without the other? Give an example to support your answer.

**Your answer:**

ORDER BY is used to sort the results of a query based on one or more columns, either in ascending or descending order. LIMIT is used to restrict the number of rows returned by a query. You can use ORDER BY without LIMIT to get all results sorted, and you can use LIMIT without ORDER BY to get a certain number of rows in their default order. For example, SELECT _ FROM books ORDER BY rating DESC; returns all books sorted by rating from highest to lowest, while SELECT _ FROM books LIMIT 3; returns the first three books in the table regardless of rating.

# Many to many relationships: Using join tables!

## Introduction

In this lab you will be writing queries to gain insight into our movies database. The `movies_db` consists of four tables. You are already familiar with the `movies` and the `directors` tables. The two new tables are the `users` and the `users_movies` tables.

- The `users` table simply holds user records. These records only store a `name` string of a user. 
- The `users_movies` table represents a many to many relationship between the users table and the movies table. These types of tables are sometimes referred to as "join tables". 

The naming of the table ("`users_movies`") might sound strange, but it is a common naming convention you will certainly come across. This is just a concatenation of the two table names that it is joining. 

Sometimes, the join table represents an idea that lends itself to a better name. In our case, we could have named the table `favorites` or something like that. But it's good to see and get used to this naming convention also.

### Setup

1. Ensure that you're **in this lab's folder** within the class repo. Fork and clone this github repo.

2. Open pgAdmin and find the `Database Menu`. It will be located on the **left** side. Make sure the Server and PostgreSQL 15 menus are extended by clicking the dropdown caret.

3. `Right click` on Database and select `Create Database`. A window will open. Name this Database `movies` and hit `save`.

4. Expand the `Database menu`, the `movies menu`, the `Schema menu`, and the `public menu` . Scroll down, right click `Tables` and select `PSQL tool`.

5. Within the PSQL cli use the _import_ (`\i`) psql command to create the `directors`, `movies`, `users` & `users_movies` tables and seed their data. **Make sure of the correct path on your device and run these commands in this order.**

```
\i /Users/<yourname>/2023/java-seir/labs/sql-joins-lab/movies_db/directors.sql
\i /Users/<yourname>/2023/java-seir/labs/sql-joins-lab/movies_db/movies.sql
\i /Users/<yourname>/2023/java-seir/labs/sql-joins-lab/movies_db/users.sql
\i /Users/<yourname>/2023/java-seir/labs/sql-joins-lab/movies_db/users_movies.sql 
```

After that, you should be all set to write the queries requested below.

For this lab, you are expected to use the psql command line interface. For your convenience though, I have added a `queries.sql` file to movies_db directory. Feel free to write your queries in there and run them in psql with the `\i` command. It should look something like this:

```
$ psql movies_lab_db
psql (9.6.1)
Type "help" for help.

movies_lab_db=# \i queries.sql
 id |  name
 ----+---------
 1 | John
 2 | Ari
 3 | Ramsey
 4 | Drew
 5 | J
 6 | Dominic
(6 rows)

movies_lab_db=#
```

As you can see, my `queries.sql` file probably had something like `SELECT * FROM users;` in it.

### Queries

1. List all the movie titles and their corresponding directors.
2. Select the movie title and user name for all of the "favorites" represented by the `users_movies` table.
3. List the movies with the number of favorites they have.
4. List the names of directors along with the number of favorites that exist for all of the movies they've made, ordered by number of favorites descending.
5. List the user name, director name and favorite count of all of the user/director combinations (based on the `users_movies` table).

### Deliverables

- A completed `queries.sql` that has SQL queries that accomplish the above four requests.


## How to submit homework

### Setup

- Step 1. Fork the repository
- Step 2. Clone your fork

### Submitting work

- Step 1. Create a folder for the specific homework
- Step 2. Push to your fork
- Step 3. Submit a pull request
- Step 3.1. Add a title and comment

In the comment section, you must add the following:

```text
* Comfortability [0 to 5]
* Completeness [0 to 5]
* What was a win?
* What was a challenge?
* Any other comments
```

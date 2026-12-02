# SQL Bootcamp for Data Engineers (MySQL): Complete Study Notes and Follow-Along Guide

*Built from the 6-hour “SQL Bootcamp: The Ultimate Guide” transcript. Written as if you are 15 and brand new to SQL: every idea gets a real-life analogy, a diagram, exact code, the errors the presenter hit (and how he fixed them), and interview questions.*

## How to Use These Notes

- This is a **hands-on course**, so the notes are a **follow-along guide**. Open MySQL Workbench next to this doc and **type every query yourself**. You master SQL by doing SQL.
- Each section follows the same recipe: **Big idea → Analogy → Numbered steps with exact code → Why we do it → ⚠️ Errors you may hit → ✅ Checkpoint → Interview questions**.
- Legend: 🌟 = real-life analogy or example, 💡 = “Simple English” jargon buster, ⚠️ = error, trap or common mistake, ✅ = checkpoint (what you should see on your screen), 🎯 = interview tip.
- Anything I added that was **not** said in the video is marked *(extra)*. That includes corrections, so you can tell the difference between the presenter’s words and my additions.
- All code uses **MySQL 8.0** syntax, because that is what the course uses. Other databases (SQL Server, PostgreSQL) differ in small ways, and I flag the big ones.
- The presenter’s tip: draw the diagrams in your own notebook. Revisit the hard parts (GROUP BY vs HAVING, window frames, CTEs) at least ten times.

### Prerequisites checklist (before you start)

| ✔ | Need | Notes |
| --- | --- | --- |
| ☐ | A computer (the video uses **Windows** and the Windows MySQL Installer) | macOS and Linux have equivalent installers *(extra)* |
| ☐ | Internet connection | To download MySQL and the course files |
| ☐ | **Zero SQL experience is fine** | The course starts from “what is a database?” |
| ☐ | The presenter’s **GitHub repo “SQL Bootcamp”** | Folders: **source setup** (the SQL file that builds the practice database), **SQL notes** (PDF slides), **scripts** (one .sql file per chapter). Download everything with **Code → Download ZIP** |
| ☐ | A **MySQL root password** you will remember | You will type it several times |
| ☐ | A notebook for diagrams | Draw the tables by hand |

### Fixing the Auto-Caption Typos

| Transcript says | It actually means |
| --- | --- |
| MSXL, MS Excel | Microsoft **Excel** |
| MSSQL | Microsoft **SQL Server** (a different database product) |
| vchar, vcare, var car, vchair | **VARCHAR** |
| wear clause, wear condition | **WHERE** clause |
| ax, aix, astricks, a strings | **\*** (asterisk), as in `SELECT *` |
| dim customer, dim product, fact sales | Tables **dim\_customer**, **dim\_product**, **fact\_sales** |
| CT, CTS, CTE table | **CTE** (common table expression) |
| 10th rank, D rank | **DENSE\_RANK()** |
| ddup, dduplicate | **dedup** / de-duplicate |
| SIS | the **sys** system schema |
| lead call | **LeetCode** |
| age greater than 80 (check constraint example) | Almost certainly **age greater than 18** *(extra)* |
| “Anlam / An Lamba” | the presenter’s name (ignore it) |

## The Big Picture: What You Will Build

```
  A business person speaks      You translate            SQL runs on the database
  +---------------------+     +--------------+         +---------------------------+
  | “Show average price |     | SELECT       |         | MySQL Server (back end)   |
  |  per category, only | --> | FROM         | ------> | stores the data in tables |
  |  those above 500”   |     | GROUP BY     |         | and returns a result grid |
  +---------------------+     | HAVING ...   |         +---------------------------+
     (requirement)            +--------------+
                                (your skill)
```

*Caption: the core skill of this course is turning a business sentence into SQL.*

| # | Section | What you learn | Why it matters |
| --- | --- | --- | --- |
| 1 | Why SQL and the right mindset | Requirements to SQL | This is what stakeholders actually ask for |
| 2 | Databases and SQL basics | What a database and SQL are | The foundation |
| 3 | Set up MySQL | Install server and Workbench | Your practice lab |
| 4 | DDL | CREATE, ALTER, DROP, TRUNCATE, constraints | Defining table structure |
| 5 | Keys | Unique, primary, foreign, candidate, composite, natural, surrogate | Interview favourites |
| 6 | The ecom practice database | Load the real-world style source | Realistic data to query |
| 7 | SELECT basics | SELECT, LIMIT, WHERE, AND/OR, LIKE, IN | Reading and filtering data |
| 8 | Sorting, aliases, grouping | ORDER BY, AS, GROUP BY, HAVING, execution order | Answering business questions |
| 9 | Joins and UNION | Inner, left, right, full | Combining tables |
| 10 | DML | INSERT, UPDATE, DELETE | Changing data safely |
| 11 | Transformations | Numeric, date, CAST, string, CASE WHEN | Shaping columns |
| 12 | Window functions | Running totals, frames, RANK, DENSE\_RANK, ROW\_NUMBER | Interview and KPI power tools |
| 13 | Subqueries and CTEs | Queries inside queries | Multi-step logic |
| 14 | Real-time scenarios | Nth value, remove duplicates, LAG and LEAD | Day-to-day data engineering |
| 15 | Views | Saved queries | Reuse |
| 16 | Stored procedures | Saved programs | Automating DML |
| 17 | User-defined functions | Custom transformations | Reusable logic |
| 18 | Mixed scenario practice | Cross-topic Q&A | Interview prep |
| 19 | Error log | Every error and its fix | Troubleshooting |
| 20–22 | Recap checklist, cheat sheet, code reference | Revision | Last-minute study |

---

## 1. Why SQL, and the Mindset That Makes You Good at It

### 1.1 The three reasons this course is different

1. **A complete guide** to the SQL areas data engineers actually need.
2. You learn to **convert stakeholder and business requirements into SQL code**, because nobody will tell you “apply a GROUP BY here”.
3. You tackle **real-time scenarios**, the bread and butter of data engineering interviews and daily work.

💡 **Simple English: stakeholder** = anyone who needs data to make a decision (managers, business analysts, clients).

### 1.2 SQL is used by everyone, but differently

Web developers, app developers, software engineers, analysts, scientists and data engineers all use SQL. **Data engineers use it to serve stakeholders**, so your job is not just writing syntax. It is **breaking a business sentence into SQL pieces**.

🌟 **Analogy: ordering at a restaurant.** The customer says “something spicy with no onions”. They do not say “fry at 180 degrees for 4 minutes”. The chef (you) translates the wish into cooking steps. Managers do the same with data.

### 1.3 Requirement-to-SQL translation table

| The manager says… | You think… | SQL piece |
| --- | --- | --- |
| “Only customers in France” | a filter on rows | `WHERE country = 'France'` |
| “For each category” | one result row per group | `GROUP BY category` |
| “Average price” | a calculation | `AVG(unit_price)` |
| “Only categories above 500” | a filter on a calculated value | `HAVING AVG(unit_price) > 500` |
| “Most expensive first” | sorting | `ORDER BY unit_price DESC` |
| “Top 3” | limit the rows | `LIMIT 3` |
| “Names starting with T” | pattern match | `LIKE 'T%'` |
| “A running total by date” | a window calculation | `SUM(x) OVER (ORDER BY date)` |
| “Compare to the previous day” | look at the previous row | `LAG(x) OVER (ORDER BY date)` |

**Worked example:** *“Show each product category’s average price, but only categories above 500, highest first, top 3.”*

```sql
SELECT   category,
         AVG(unit_price) AS average_price      -- each category, average price
FROM     dim_product
GROUP BY category                              -- one row per category
HAVING   AVG(unit_price) > 500                 -- only categories above 500
ORDER BY average_price DESC                    -- highest first
LIMIT    3;                                    -- top 3
```

The presenter’s promise: by the end you will be able to approach **any SQL problem** and help stakeholders with it. SQL is “English plus visualisation”: always picture what the data will look like after each clause.

### Interview Questions

**Q1. A manager asks for “sales in October for the past 3 years with a moving average”. How do you approach it?** **A:** Break it into parts: filter to month = October across three years (WHERE with date functions), aggregate sales (SUM, GROUP BY year), then apply a window function for the moving average (AVG OVER with a frame). I clarify the definition of sales and the window size first.

**Q2. Why can’t a data engineer rely only on knowing syntax?** **A:** Business people describe needs in plain language. The skill is decomposing the request into filters, groups, calculations and orderings, then mapping each piece to the right clause.

**Q3. Scenario: the output looks right syntactically but the numbers are wrong. What do you do?** **A:** Visualise the data after each step: check the row counts after WHERE, after joins, after GROUP BY. Silent logic bugs (for example missing parentheses around OR conditions) are the usual cause.

---

## 2. Databases and SQL Basics

### 2.1 What is a database?

> A **database** is a structured collection of data stored electronically. Think of it as a **digital Excel file with superpowers**.

🌟 **Analogy: from a class register to a country-wide records office.** Let us follow the presenter’s school story.

```
  1 class         ->  100s of students   ->  Excel is fine
  whole school    ->  1,000s of students ->  Excel is okay
  a whole city    ->  100,000+ students  ->  Excel becomes a mess
  a whole country ->  1,000,000+ rows    ->  you need a DATABASE
```

*Caption: Excel works at small scale. As data grows you need something built for it.*

The key insight: **storing** data is easy. The pain is **retrieving** and **updating** it.

- Pressing Ctrl+F finds one name, but it cannot answer “average marks of girls in Class 10 across the city”.
- If one student marries and changes her last name, editing one row among a million in Excel is risky and messy.
- Excel has **no rules**: you can type text where a number should be.

A database looks like Excel (tables of rows and columns) but adds powers such as **indexing, primary keys, NULL handling and constraints** (all explained later) and a language to talk to the data.

💡 **Simple English**

- **Table**: a grid of data about one thing (students, products).
- **Row / record**: one item in the table (one student).
- **Column / field**: one attribute (name, marks).
- **Schema**: in MySQL, another word for a **database**.

**Example table `students`** *(extra)*

| roll\_no | name | marks |
| --- | --- | --- |
| 1 | Aman | 92 |
| 2 | Riya | 78 |
| 3 | Sam | 95 |

### 2.2 What is SQL?

> **SQL = Structured Query Language.** It is the language you use to **talk to data stored in a structured format**. It lets you **store, retrieve and manipulate** data efficiently.

- It reads almost like English.
- It is the backbone of every data role (engineer, analyst, scientist) and is still hugely important in the AI era.
- Different databases (MySQL, SQL Server, PostgreSQL) speak slightly different **dialects**, but the concepts are the same.

🌟 **Analogy: a common language.** You and your friend both speak English, so you can talk. You and the database need a shared language, and that language is SQL.

```sql
-- Plain English: “Show me the names of students who scored above 90.”
SELECT name
FROM   students
WHERE  marks > 90;
-- Result: Aman, Sam
```

|  | Excel | Database + SQL |
| --- | --- | --- |
| Handles | Small data | Millions to billions of rows |
| Finding data | Ctrl+F, filters | Powerful queries with SQL |
| Rules on data | None | Data types, constraints, keys |
| Updating | Manual | One SQL command can fix many rows |
| Speed on big data | Slow and fragile | Built for it (indexes) |

💡 The presenter also says SQL knowledge is not “being bilingual” like English plus Hindi. It is a technical skill, like knowing Python.

✅ **Checkpoint:** Can you explain why a city-wide student record is a bad fit for Excel in two sentences?

### Interview Questions

**Q1. What is a database and how is it different from an Excel sheet?** **A:** A database is a structured, electronic collection of data. Unlike Excel it enforces rules (types, keys, constraints), handles huge volumes efficiently, supports fast searching via indexes, and is queried with SQL.

**Q2. What is SQL?** **A:** Structured Query Language, the standard language to store, retrieve and manipulate data in relational (table-based) databases.

**Q3. Scenario: a company keeps customer records in 40 Excel files. Name three problems and how a database helps.** **A:** Duplicates and inconsistent data (constraints and keys fix it), slow search across files (indexed queries), and no safe multi-user updates (the database handles concurrent access).

**Q4. What does “schema” mean in MySQL?** **A:** In MySQL, schema is a synonym for database. In some other systems it means a namespace inside a database.

---

## 3. Setting Up Your SQL Lab: MySQL Server and Workbench

### 3.1 The idea

To run SQL you need **two pieces**:

```
  YOU type SQL in                              does the real work
  +----------------------+   port 3306   +-----------------------+
  |  MySQL WORKBENCH     | ------------> |   MySQL SERVER        | --> databases on disk
  |  (front end / UI)    | <------------ |   (back end)          |
  +----------------------+  results      +-----------------------+
```

*Caption: Workbench is the window you type in. The server is the engine that stores and queries the data.*

🌟 **Analogy: a restaurant.** Workbench is the **ordering tablet** at your table; the server is the **kitchen**. You never walk into the kitchen. You just send orders and receive food.

**Why MySQL?** It is open source, the most popular open-source SQL server, easy to set up, has a friendly UI, and is booming in the AI world. The presenter’s advice: when you are learning, go with MySQL (Microsoft SQL Server is also popular).

### 3.2 Follow-along steps (Windows)

**Step 1. Download the installer**

1. Open your browser and search **download MySQL**. Open the **MySQL Community Downloads** page (accept cookies if asked).
2. Click **MySQL Installer for Windows**.
3. Choose the **second (larger, full) installer**. It contains every component you need.
4. Click **Download**, then **No thanks, just start my download**.

**Step 2. Start the installer**

1. Run the downloaded installer. Click **Yes** on the Windows security prompt.
2. If it says an upgrade of the installer is available, click **Yes** to upgrade.

**Step 3. Choose what to install** *(why: the installer is a catalogue; you must add items)*

1. Click **Add**.
2. Expand **MySQL Servers → MySQL Server → 8.0** and move it to the right-hand list with the green arrow. This is the **back end**.
3. Expand **Applications** and add **MySQL Workbench**. This is the **front end**. (You do **not** need Shell or Router.)
4. Expand **Documentation** and add **Samples and Examples**. This gives you sample databases to practise on.
5. Click **Next**.

**Step 4. Install**

1. Leave the default install directories, click **Next**. If a warning appears, continue.
2. Click **Execute**. Wait until the server, Workbench and samples all show as installed.
3. Click **Next** through the configuration pages and **leave defaults** (use the recommended authentication option).

**Step 5. Set the root password** *(this is the master password of your server)*

1. On the accounts screen, create a strong password and click **Check**.
2. ⚠️ **Gotcha:** if you installed MySQL before, the installer asks for the **current root password** instead of letting you create a new one. Enter your **previous password**. If this is your first install, you will simply create one. **Write it down**; you will need it often.

**Step 6. Server startup option**

1. When asked **Start MySQL Server at system startup**, keep it ticked (the presenter says “sure, why not”).
2. Click **Next → Execute → Finish**. The server configuration is now successful.

**Step 7. Configure Samples and Examples**

1. Enter your root password, click **Check**, then **Next → Execute → Finish**. This loads the sample databases (for example **sakila**).
2. Tick **Start MySQL Workbench after setup** and click **Finish**.

**Step 8. Connect Workbench to the server**

1. On the Workbench home page, click the **local connection tile** (your local MySQL instance).
2. Enter the root password and click **OK** (tick **Save password** if you like).
3. *(Optional)* Click the wrench icon on the tile to see the connection details: host (localhost), **port 3306** (the same in almost every installation).

**Step 9. Explore the Schemas panel**

1. In the left **Schemas** panel you will see databases such as **sys** and **sakila** (and any old ones you created earlier).
2. Expand **sakila → Tables**. The tables were created automatically. We will build our own tables soon.

**Step 10. Run a test query**

1. Open a new SQL tab (the canvas), type any simple statement such as `SELECT 1;`.
2. Click the **lightning icon** (Execute). The result appears in the grid below.

✅ **Checkpoint:** Workbench shows your connection, the Schemas list includes **sakila**, and your test query returns a result grid.

### 3.3 A tour of the Workbench screen

| Part | What it is | Notes |
| --- | --- | --- |
| **Query editor (the “canvas”)** | The area where you write SQL | All CREATE, SELECT, UPDATE statements go here |
| **Execute button (lightning)** | Runs your SQL | With **nothing selected** it runs the **whole script**; with **text selected** it runs **only the selection** |
| **Save button** | Saves the script as a .sql file | The presenter saves one file per chapter (chapter 2, chapter 3…) as revision notes |
| **Limit rows dropdown** | Caps rows returned (for example **Limit to 100 rows**) | Good practice: saves compute and keeps the screen fast |
| **Result grid** | Shows the output of a SELECT |  |
| **Action output panel** | Shows each statement that ran, with success or error messages | Read it whenever something fails |
| **Schemas panel** | Lists databases, tables, columns | Click refresh after creating objects |

Keyboard shortcuts *(extra)*: **Ctrl+Enter** runs the current statement; **Ctrl+Shift+Enter** runs everything (or the selection).

### Interview Questions

**Q1. What is the difference between MySQL Server and MySQL Workbench?** **A:** The server is the back-end engine that stores data and executes SQL. Workbench is a front-end GUI client used to write queries and browse objects. Workbench can connect to many servers.

**Q2. What is port 3306?** **A:** The default network port the MySQL server listens on for client connections.

**Q3. Scenario: Workbench says it cannot connect to the server. How do you troubleshoot?** **A:** Check that the MySQL service is running, verify host and port (3306), confirm the username and password, and check firewall rules or whether another instance is using the port.

**Q4. Scenario: your script contains 10 statements but you only want to run one. How?** **A:** Select that statement with the mouse and click Execute (or use the shortcut for the current statement). Without a selection, Execute runs the whole script.

**Q5. Why use the “limit rows” setting while exploring a big table?** **A:** It stops the client returning millions of rows, saving compute, time and memory.

---

## 4. DDL: Defining the Structure (CREATE, ALTER, DROP, TRUNCATE) and Constraints

### 4.1 The three families of SQL commands

| Family | Full name | Works on | Main commands | Analogy |
| --- | --- | --- | --- | --- |
| **DDL** | **D**ata **D**efinition **L**anguage | The **structure** (the blueprint) | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` | An architect drawing the building plan |
| **DML** | **D**ata **M**anipulation **L**anguage | The **data inside** the structure | `INSERT`, `UPDATE`, `DELETE` | Moving furniture in, out and around |
| **DQL** | **D**ata **Q**uery **L**anguage | **Reading** data | `SELECT` | Looking at the furniture |

- **Easy memory rule:** DDL changes the **structure**. DML changes the **data**.
- In day-to-day talk people lump DQL together with DML. It is not technically correct, but you will hear it.
- **For a data engineer:** DDL is mostly the job of DBAs (it creates your *source*), so you rarely write it. At most you use `CREATE`. But you must understand it, because it is the backbone of everything.

```
   DDL (structure)                  DML / DQL (data)
  +-------------------+            +---------------------------+
  | CREATE TABLE ...  |  builds    | INSERT / UPDATE / DELETE  |
  | ALTER TABLE ...   | -------->  | SELECT ...                |
  | DROP / TRUNCATE   |  the box   | work with what is inside  |
  +-------------------+            +---------------------------+
```

*Caption: DDL builds and reshapes the box. DML and DQL work with what is inside it.*

### 4.2 Follow along: create a database and a table

**Step 1. Create a database**

```sql
-- Create a database called sales (the presenter’s first example)
CREATE DATABASE sales;
```

1. Click **Execute**. Then right-click the Schemas panel and **Refresh All**. **sales** appears.
2. Expand it: **Tables** is empty because we have not created any table yet.

💡 `--` starts a **comment**. SQL ignores the rest of that line. Use comments to leave notes for yourself.

**Step 2. Run only part of a script** *(why: running the whole file again would try to create `sales` twice and fail)*

1. Select just the statement you want with your mouse.
2. Click **Execute**. Only the selection runs.

**Step 3. Tell MySQL which database to use**

```sql
CREATE TABLE stores;     -- ❌ this fails
```

⚠️ **Two reasons it fails:**

1. MySQL does not know **which database** to create the table in. It is obvious to you, not to MySQL.
2. A table with **no columns** is not allowed.

Two ways to pick the database:

- **Way 1 (code):** `USE sales;`
- **Way 2 (click):** **double-click** `sales` in the Schemas panel. It turns **bold**, which means it is now the active (default) database. This avoids writing `USE` every time.

**Step 4. Create a table with columns**

```sql
USE sales;

CREATE TABLE stores (
    store_id   INT,             -- whole numbers only
    store_name VARCHAR(200)     -- text up to 200 characters
);
```

1. Run it. Refresh. Expand **Tables → stores → Columns**. You should see `store_id` and `store_name`.

💡 **Why data types matter:** in Excel you can type anything anywhere. In a database you promise what each column will hold. If you declare `INT`, MySQL will refuse text. That is built-in validation.

| Type | Holds | Notes |
| --- | --- | --- |
| `INT` | Whole numbers | `store_id` |
| `VARCHAR(n)` | Text up to **n** characters | The presenter says “vchar”; **n** is the maximum length |
| `CHAR(n)` | Text of **fixed** length n | Reserves n characters of memory every time |
| `FLOAT` | Decimal numbers | Used later for temperatures |
| `DATE`, `DATETIME` | Dates, date and time | Used in the date functions section |

**CHAR vs VARCHAR:** `CHAR(200)` always reserves memory for 200 characters. `VARCHAR(200)` uses only what the value needs and 200 is just the **maximum**. For store names of 10 to 20 letters, VARCHAR wastes no space. Go over the limit and MySQL throws an error.

**Step 5. A first taste of DML: insert rows** *(the presenter shows this early because constraints need data)*

```sql
INSERT INTO stores
VALUES (1, 'store_xyz'),
       (2, 'store_abc');
```

- Values go in the **same order as the columns**.
- In SQL, text values go in **single quotes**.

**Step 6. Insert into only some columns**

```sql
INSERT INTO stores VALUES (3);                 -- ❌ Column count doesn't match value count at row 1
INSERT INTO stores (store_id) VALUES (3);      -- ✅ name the columns you are filling
```

The second row gets `NULL` in `store_name` because nothing stops it.

| store\_id | store\_name |
| --- | --- |
| 1 | store\_xyz |
| 2 | store\_abc |
| 3 | NULL |

✅ **Checkpoint:** `SELECT * FROM stores;` shows those three rows.

### 4.3 Constraints: the rules of the table

💡 **Simple English: constraint** = a **rule** applied to a column to protect the accuracy and integrity of your data. Data types are a basic rule; constraints go further.

🌟 **Analogy: an online form.** A good form says “email is required” (NOT NULL), “this username is taken” (UNIQUE), “age must be 18 or more” (CHECK), and pre-fills your country (DEFAULT). Constraints are those rules, enforced by the database itself, even if a person or pipeline makes a mistake.

| Constraint | Rule | Example | Error if broken |
| --- | --- | --- | --- |
| `NOT NULL` | The column can never be empty | `store_name VARCHAR(200) NOT NULL` | Field doesn’t have a default value |
| `UNIQUE` | No two rows may share the same value | `store_id INT UNIQUE` | Duplicate entry |
| `PRIMARY KEY` | **NOT NULL + UNIQUE** combined (details in Section 5) | `id INT PRIMARY KEY` | Duplicate entry / cannot be null |
| `CHECK` | A custom rule | `age INT CHECK (age > 18)` | Check constraint violated |
| `DEFAULT` | A value used when none is given | `country VARCHAR(50) DEFAULT 'India'` | (none; it fills in a value) |

⚠️ The presenter’s check example says “age greater than 80”, which is most likely a slip for **18**.

**Step 7. Create a table with constraints and break the rules on purpose**

```sql
CREATE TABLE stores_new (
    store_id   INT UNIQUE,                 -- no repeated ids
    store_name VARCHAR(200) NOT NULL       -- name is mandatory
);

INSERT INTO stores_new (store_id) VALUES (3);
-- ❌ Error 1364: Field 'store_name' doesn't have a default value
-- (we said store_name must not be NULL, and we gave it nothing)

INSERT INTO stores_new VALUES (1, 'store_xyz');   -- ✅ works

INSERT INTO stores_new VALUES (1, 'store_abc');   -- ❌ Error 1062: Duplicate entry '1' (UNIQUE) (extra)
```

The same table **without** constraints (`stores`) happily accepted a row with a NULL name. That is why constraints exist.

**Constraints with DEFAULT and CHECK** *(extra: syntax the presenter only described)*

```sql
CREATE TABLE members (
    member_id INT PRIMARY KEY,
    name      VARCHAR(100) NOT NULL,
    age       INT CHECK (age > 18),
    country   VARCHAR(50) DEFAULT 'India'
);
```

**Why a data engineer needs this (the presenter’s point):** you are a **consumer** of databases. If your pipeline fails with “duplicate entry” or “column cannot be null”, you must recognise the concept to troubleshoot it. You also use constraints (lightly) when building a warehouse.

### 4.4 DROP vs TRUNCATE

Both look similar and are easy to confuse.

|  | `DROP TABLE` | `TRUNCATE TABLE` | `DELETE` (a DML command, preview) |
| --- | --- | --- | --- |
| Removes | The **whole table** (data **and** structure) | **All rows** only | **Chosen rows** (with WHERE) or all |
| Table still exists afterwards? | **No** | **Yes**, empty | Yes |
| Column definitions kept? | No | Yes | Yes |
| Family | DDL | DDL | DML |
| Analogy | **Demolishing** the building | **Emptying every room** but keeping the building | **Removing certain items** from rooms |

```
  BEFORE            DROP TABLE            TRUNCATE TABLE
 +---------+        (table gone)          +---------+
 | id name |        (nothing left)         | id name |   <- columns stay
 | 1  a    |                              |  (empty)|   <- rows gone
 | 2  b    |                              +---------+
 +---------+
```

*Caption: DROP removes the table itself. TRUNCATE keeps the blueprint and removes the contents.*

```sql
DROP TABLE stores_new;      -- refresh: stores_new has disappeared from the Schemas panel
TRUNCATE TABLE stores;      -- 0 row(s) affected; the table is still there but empty
```

⚠️ **Be careful:** in MySQL, DDL commands commit immediately, so you **cannot roll back** a DROP or TRUNCATE *(extra)*. Double-check the table name before you run them.

### 4.5 ALTER: change the structure later

Situation: you created `stores_new`, inserted data, then realised you forgot a column. You **cannot** just add a value for a column that does not exist. You must change the structure with `ALTER`.

```sql
-- Recreate the table and a row first (the presenter drops it and rebuilds it)
CREATE TABLE stores_new (
    store_id   INT UNIQUE,
    store_name VARCHAR(200) NOT NULL
);
INSERT INTO stores_new VALUES (1, 'store_xyz');

-- 1) Add a column
ALTER TABLE stores_new ADD COLUMN store_city VARCHAR(200);

-- 2) Rename it
ALTER TABLE stores_new RENAME COLUMN store_city TO store_location;

-- 3) Other changes the presenter mentions: drop a column
ALTER TABLE stores_new DROP COLUMN store_location;    -- (extra syntax)
```

- Refresh and open **Columns** to see the changes.
- `ALTER` changes the **structure** (the table or other objects), never the data rows.
- Existing rows get `NULL` in a newly added column.

✅ **Checkpoint:** you can create a database, create a table, add constraints, break them on purpose, drop vs truncate, and alter a table.

### Interview Questions

**Q1. DDL vs DML vs DQL?** **A:** DDL defines or changes structure (CREATE, ALTER, DROP, TRUNCATE). DML changes data (INSERT, UPDATE, DELETE). DQL reads data (SELECT), though people often group it with DML.

**Q2. DROP vs TRUNCATE vs DELETE?** **A:** DROP removes the whole table. TRUNCATE empties the table but keeps its structure. DELETE removes selected rows (using WHERE) and is a DML command. In MySQL, DROP and TRUNCATE are DDL and cannot be rolled back.

**Q3. CHAR vs VARCHAR?** **A:** CHAR is fixed length and always reserves its full size; VARCHAR is variable length and uses only the space needed up to a maximum.

**Q4. What are constraints? Name five.** **A:** Rules that enforce data integrity: NOT NULL, UNIQUE, PRIMARY KEY, FOREIGN KEY, CHECK, DEFAULT.

**Q5. Scenario: your load fails with “Field ‘store\_name’ doesn’t have a default value”. What does it mean and how do you fix it?** **A:** The column is NOT NULL and the INSERT did not supply a value. Either provide the value in the pipeline, handle missing values upstream, or (if the business agrees) give the column a DEFAULT.

**Q6. Scenario: a nightly pipeline fails with “Duplicate entry ‘1’ for key”. Why, and what are your options?** **A:** A UNIQUE or PRIMARY KEY constraint rejected a repeated value, probably because the same data was loaded twice. De-duplicate the incoming data, or use an upsert so existing keys are updated instead of re-inserted.

**Q7. Scenario: you must add a column to a live table with millions of rows. How?** **A:** `ALTER TABLE ... ADD COLUMN`. Existing rows get NULL (or the DEFAULT) in the new column. Do it at a quiet time, because large tables can take a while.

---

## 5. Keys: Unique, Primary, Foreign, Candidate, Composite, Natural and Surrogate

The presenter says you do not need to master every key, but you must **know** them all. They are interview favourites. Draw the tables by hand as you read.

🌟 **Analogy: ID cards.** A key is how a database tells rows apart, like an ID number on a card. Some IDs are unique (passport number), some link you to another office (your school’s student ID on your library card), and some are made up just for convenience (a queue token number).

### 5.1 Unique key

> A **unique key** is a column (or combination of columns) where **every value is different**.

**Example table `products`**

| id | name | price | category |
| --- | --- | --- | --- |
| 1 | a | 10 | x |
| 2 | bb | 10 | x |
| 3 | cc | 20 | y |

- `id` is unique (1, 2, 3). `name` is unique (a, bb, cc). So this table has **two unique keys**.
- `price` repeats (10, 10) and `category` repeats (x, x), so they are **not** unique keys.
- A table can have **many** unique keys.
- **NULL rule:** the presenter says a unique key can hold one NULL. *(Extra: this is database-specific. SQL Server allows only one NULL in a unique column; MySQL allows several, because NULL means “unknown”.)*

### 5.2 Primary key

> A **primary key** is the “pro version” of a unique key: it **uniquely identifies each row**, and it **can never be NULL**. A table can have **only one**.

| id | name | price | category |
| --- | --- | --- | --- |
| 1 | A | 10 | y |
| 2 | BB | 10 | y |
| 3 | C | 20 | y |
| 4 | NULL | 10 | y |

- Unique keys here: `id` and `name` (NULL counts as one unknown value).
- **Primary key: only `id`.** `name` has a NULL, and a primary key cannot.

```sql
CREATE TABLE products (
    id       INT PRIMARY KEY,             -- unique + not null, only one per table
    name     VARCHAR(100) UNIQUE,         -- another unique key is fine
    price    INT,
    category CHAR(1)
);
```

|  | Unique key | Primary key |
| --- | --- | --- |
| Duplicates allowed? | No | No |
| NULL allowed? | Yes (rules vary by database) | **No** |
| How many per table? | **Many** | **Only one** |
| Purpose | Prevent duplicates in a column | **The** identifier of each row |

🎯 **Interview answer:** “A primary key uniquely identifies a record. It is the combination of NOT NULL and UNIQUE, and there is only one per table.” (The presenter jokes that when asked this, you should answer confidently, but not as if it were a silly question.)

### 5.3 Foreign key

The word **foreign** means *outside*. A foreign key is a column that is the **primary key of a different table**.

**Two rules that make a column a foreign key**

1. It is the **primary key of another table**.
2. It is the **joining column** between the two tables.

🎯 **Smart answer to the interview question “what is a foreign key?”:** reply with a question: **“In which table’s context?”** A column is only foreign relative to a table.

**`products` table** (primary key: `id`)

| id | name | price | category\_id |
| --- | --- | --- | --- |
| 1 | A | 10 | 3 |
| 2 | BB | 20 | 3 |
| 3 | CC | 10 | 1 |

**`category` table** (primary key: `category_id`)

| category\_id | category\_name | category\_group |
| --- | --- | --- |
| 1 | Food | Grocery |
| 2 | Shoes | Merchandise |
| 3 | Clothes | Merchandise |

```
  products                             category
  +----+------+-------+-------------+   +-------------+---------------+
  | id | name | price | category_id |   | category_id | category_name |
  +----+------+-------+------+------+   +------+------+---------------+
  | 1  | A    | 10    |  3  -+-------------> |  3   | Clothes      |
  | 2  | BB   | 20    |  3  -+-------------> |  3   | Clothes      |
  | 3  | CC   | 10    |  1  -+-------------> |  1   | Food         |
                         FOREIGN KEY              PRIMARY KEY
```

*Caption: `category_id` in products points to the primary key of category. That makes it a foreign key in the products table.*

- **In the products table’s context:** `category_id` is a foreign key.
- **In the category table’s context:** there is **no** foreign key, because none of its columns is the primary key of another table.
- Using it, you can **join** the tables to find that products 1 and 2 are “Clothes”.

```sql
CREATE TABLE category (
    category_id    INT PRIMARY KEY,
    category_name  VARCHAR(50),
    category_group VARCHAR(50)
);

CREATE TABLE products (
    id          INT PRIMARY KEY,
    name        VARCHAR(50),
    price       INT,
    category_id INT,
    FOREIGN KEY (category_id) REFERENCES category (category_id)   -- the link (extra syntax)
);
```

The database now **refuses** a product whose `category_id` does not exist in `category`. That is what “ensures values in column A exist in another table’s primary key” means.

### 5.4 Candidate key

> **Candidate keys** are all the columns that **could** become the primary key. You then **choose** one of them as the primary key.

**`customers` table**

| id | name | email | phone | gender |
| --- | --- | --- | --- | --- |
| 1 | Rahul | r@mail.com | 90001 | male |
| 2 | Priya | p@mail.com | 90002 | female |
| 3 | Love | l@mail.com | 90003 | male |

- `id`: unique, a candidate. `email`: unique, a candidate. `phone`: unique, a candidate.
- `name`: can repeat (two Priyas), so it is **not** a candidate. `gender`: repeats, **not** a candidate.
- So there are **three candidate keys**: id, email, phone.
- You pick **one** as the primary key (the “chosen one”). Any of the three is valid. The unchosen candidates are often called **alternate keys** *(extra)*.

🌟 **Analogy:** job interviews. Everyone shortlisted is a *candidate*. Only one gets hired and becomes *the* primary key.

### 5.5 Composite key

Sometimes **no single column** is unique, yet the table still needs a primary key. Then you **combine columns**.

**`orders` table** (one order can contain several products)

| order\_id | product\_id | amount | size | location |
| --- | --- | --- | --- | --- |
| 1 | 101 | 1000 | XL | California |
| 1 | 201 | 2000 | S | Bangalore |
| 2 | 101 | 1000 | XL | Tamil Nadu |

- `order_id` repeats (1, 1). `product_id` repeats (101, 101). `location` is unique today but will repeat tomorrow (another order from Bangalore), so it is a poor key.
- But the **pair** (order\_id, product\_id) is unique: (1,101), (1,201), (2,101).
- A primary key made of **more than one column** is a **composite key**.

```sql
CREATE TABLE orders_demo (
    order_id   INT,
    product_id INT,
    amount     INT,
    size       VARCHAR(10),
    location   VARCHAR(50),
    PRIMARY KEY (order_id, product_id)      -- composite key (extra syntax)
);
```

### 5.6 Natural key vs surrogate key

**Natural key (business key):** an ID that **has real business meaning**, like an Amazon order id such as a long code with letters and numbers. It is not officially a separate kind of key; it is jargon for “the ID the business already uses”.

**Problem:** natural keys can be **long and awkward**. They are slow to join on and awkward to update.

**Surrogate key:** an **artificial** key with **no business meaning**, usually an **auto-incrementing number** (1, 2, 3…) created just to **replace** a long natural key. It is used a lot on the **data engineering side**, for example in warehouse dimension tables.

| order\_sk (surrogate) | order\_id (natural, long) | name | price |
| --- | --- | --- | --- |
| 1 | 402-8832911-5539548 | iPhone | 2000 |
| 2 | 402-1166340-7712251 | Samsung | 2100 |
| 3 | 402-9910073-1124402 | Headset | 200 |

```sql
CREATE TABLE orders_sk (
    order_sk INT AUTO_INCREMENT PRIMARY KEY,   -- surrogate key: MySQL adds 1 each time (extra syntax)
    order_id VARCHAR(30),                      -- natural / business key
    name     VARCHAR(50),
    price    INT
);
```

|  | Natural key | Surrogate key |
| --- | --- | --- |
| Meaning | Real business meaning | **None** (artificial) |
| Typical form | Long text or code | Small auto-increment number |
| Joins and updates | Slower and clumsier | **Fast and easy** |
| Example | Order id from Amazon | 1, 2, 3 |

### 5.7 All the keys at a glance

| Key | One-line meaning | NULL allowed? | How many per table? |
| --- | --- | --- | --- |
| **Unique key** | Every value different | Depends on database | Many |
| **Primary key** | Uniquely identifies a row | **No** | **One** |
| **Foreign key** | Primary key of another table; used to join | Yes (usually) | Many |
| **Candidate key** | Any column that *could* be the primary key | n/a | Many |
| **Composite key** | A key made of 2 or more columns | No (as a primary key) | One primary |
| **Natural key** | An ID with business meaning | n/a | n/a |
| **Surrogate key** | An artificial auto-number | No | n/a |

✅ **Checkpoint:** for the `customers` table above, name the candidate keys and choose a primary key.

### Interview Questions

**Q1. Primary key vs unique key?** **A:** Both enforce uniqueness. A primary key also forbids NULL and there is only one per table; a table can have several unique keys, and they may allow NULL (database-specific).

**Q2. What is a foreign key?** **A:** First ask “in which table?”. In that table, it is a column that references the primary key of another table and is used to join them, enforcing that the referenced value exists.

**Q3. What are candidate keys?** **A:** All columns (or column sets) that could uniquely identify a row. One is chosen as the primary key; the rest are alternate keys.

**Q4. Scenario: an order\_items table has order\_id and product\_id, and an order can have many products. What is the primary key?** **A:** A composite key of (order\_id, product\_id), since neither alone is unique. Alternatively add a surrogate key and keep a UNIQUE constraint on the pair.

**Q5. Natural vs surrogate key, and why do warehouses use surrogate keys?** **A:** A natural key carries business meaning but can be long or may change. A surrogate key is an artificial small number: faster joins, stable even if the business key changes, and it allows keeping multiple versions of a row.

**Q6. Scenario: you try to insert a product with category\_id = 9, but the category table has no such id, and the insert fails. Why and how to fix?** **A:** The foreign key constraint blocks orphan rows. Insert the parent row (category 9) first, or correct the child value.

**Q7. Can a table exist without a primary key?** **A:** Technically yes in MySQL, but it is bad practice: you cannot reliably identify or update a single row, and duplicates creep in.

---

## 6. Build the Practice Database: ecom

### 6.1 Why a custom database?

Workbench already gives you **sakila**, but the presenter wants you to practise on a **real-world style source** and not depend on anything that may be missing on your computer. So you will build a database called **ecom** from a script in his GitHub repo. It is designed as a **dimensional data model** (fact and dimension tables), the way real companies organise data for analytics.

🌟 **Analogy:** `fact_sales` is the shopkeeper’s **diary of every sale** (numbers and IDs). The `dim_` tables are the **address book, catalogue and calendar** that explain who, what and when. You do not need to learn the modeling theory now. You are only learning how to **query** it.

```
               +--------------+
               | dim_customer |
               +------+-------+
                      |
  +-------------+  +--+-----------+  +-----------+
  | dim_product +--+  fact_sales  +--+ dim_date  |
  +-------------+  +--+-----------+  +-----------+
                      |
               +------+-------+
               |  dim_store   |
               +--------------+
```

*Caption: the ecom database. One fact table in the middle, four dimension tables around it.*

### 6.2 Follow-along steps

**Step 1. Create the database**

```sql
CREATE DATABASE ecom;
```

Run it, then refresh the Schemas panel. **ecom** appears.

**Step 2. Get the setup script**

1. Open the presenter’s GitHub repo **SQL Bootcamp** and go to the **source setup** folder.
2. Open the **.sql file**, copy **all** the code.
3. In Workbench, open a **new SQL tab** and paste it.

**Step 3. Make ecom the active database** *(do this BEFORE running)*

1. **Double-click `ecom`** in the Schemas panel so it turns **bold**.

⚠️ **The presenter’s mistake:** he ran the script first and every table landed in the **old default schema** (named `xyz` on his laptop) because ecom was not selected. **Fix:** double-click `ecom` (it turns bold) and **re-run** the script. Without an active database, MySQL puts new tables in whichever database is currently active.

**Step 3b. Run the script**

1. Click **Execute**. It runs for **1 to 2 minutes** because it creates tables and inserts lots of rows. Wait until it stops.

**Step 4. Check the result**

1. Right-click the Schemas panel, **Refresh All**.
2. Expand **ecom → Tables**.

✅ **Checkpoint:** you see five tables: **dim\_customer, dim\_date, dim\_product, dim\_store, fact\_sales**.

**Step 5. Save your script** Save it as your chapter file (for example `chapter_02_setup.sql`). The presenter also uploads each chapter file to GitHub as a cheat sheet.

**Columns you will use** (as seen in the video)

| Table | Columns mentioned |
| --- | --- |
| `dim_customer` | customer\_key, customer\_id, first\_name, last\_name, gender, email, phone\_number, country, state, city, join\_date (**500 customers**; phone numbers are fake) |
| `dim_product` | product\_key, product\_id, product\_name, category, unit\_price, launch\_date |
| `dim_date` | date and related date columns |
| `dim_store`, `fact_sales` | store and sales details |

### Interview Questions

**Q1. What do the prefixes `dim_` and `fact_` mean?** **A:** `dim_` tables are dimensions (descriptive context such as customers or products). `fact_` tables hold measurable events (sales) with keys pointing to the dimensions.

**Q2. Scenario: you ran a setup script and the tables appear in the wrong database. What happened?** **A:** The target database was not selected, so objects were created in the currently active database. Select the right database (USE or double-click), drop the misplaced tables, and re-run.

**Q3. Why practise on a dimensional model rather than random tables?** **A:** It mirrors the structure of real analytics sources, so the queries you learn (joins, aggregations) are the ones you will write at work.

---

## 7. SELECT Basics: Reading and Filtering Data (DQL)

This is the **query part**: given a ready database, how do you read it? Start slow and level up step by step.

### 7.1 SELECT: your first query

**Step 1. Read every column**

```sql
SELECT *               -- * means ALL columns
FROM   dim_customer;   -- from which table
```

- Read it as English: “select everything from dim\_customer”.
- The semicolon `;` ends the statement.

**Step 2. Read only some columns**

```sql
SELECT customer_id, email
FROM   dim_customer;
```

Name the columns, separated by commas. You get just those two.

**Step 3. Format your code (indentation)**

```sql
-- messy (works, but hard to read when queries reach 50 lines)
select customer_id, email from dim_customer;

-- tidy: one clause per line, columns indented
SELECT
    customer_id,
    email
FROM dim_customer;
```

The presenter’s advice: queries will grow to **dozens of lines**, so readable layout is a habit that makes you a better developer.

### 7.2 LIMIT: control how many rows you get

The table has **500** customers. Workbench’s “Limit to 100 rows” setting caps the grid, but you can also do it **in code**, which works in any tool:

```sql
SELECT * FROM dim_customer LIMIT 10;    -- first 10 rows
SELECT * FROM dim_customer LIMIT 20;    -- first 20 rows
```

Good practice: always limit while exploring. It **saves compute resources**.

### 7.3 WHERE: filter the rows (the condition)

💡 **Simple English: WHERE** = a condition. The presenter calls filtering “pruning” the data: cutting away rows you do not need, like the **filter button** in Excel. WHERE is the code behind it.

🌟 **Analogy:** a sieve. Everything goes in, only rows that pass your condition fall through.

```sql
SELECT *
FROM   dim_customer
WHERE  gender = 'Female';          -- text values go in quotes
```

Only female customers come back. (MySQL text comparison is case-insensitive by default, so `'female'` matches too.) *(extra)*

**Comparison operators**

| Operator | Meaning | Example |
| --- | --- | --- |
| `=` | equals | `country = 'France'` |
| `<>` or `!=` | not equal | `gender <> 'Male'` |
| `>` / `<` | greater / less than | `unit_price > 100` |
| `>=` / `<=` | greater or equal / less or equal | `customer_key >= 10` |

**Rule: you can write only ONE `WHERE` in a statement.** To add more conditions, use `AND` or `OR` inside it.

**Add a second condition with AND**

```sql
SELECT *
FROM   dim_customer
WHERE  gender = 'Female'
  AND  country = 'France';         -- BOTH must be true
```

**Best practice: wrap each condition in brackets**

```sql
WHERE (gender = 'Female') AND (country = 'France')
```

The presenter learned this from a teacher: it prevents **silent bugs**, errors that raise no error message but give wrong results. You will not notice them in small queries, but in large ones they are nearly impossible to find.

**Filter on dates and numbers**

```sql
SELECT *
FROM   dim_customer
WHERE  (gender = 'Female')
  AND  (country = 'France')
  AND  (join_date > '2021-12-31');     -- dates: 'YYYY-MM-DD' in quotes

SELECT * FROM dim_customer WHERE customer_key > 100;    -- numbers: no quotes
```

In the presenter’s data this filter left **two records** (the 2021 record disappeared). Visualise it: the data shrinks every time you add a condition.

### 7.4 OR, and the silent-error trap

**Requirement:** all **female** customers who are **either** from France **or** joined after 2021.

```sql
-- ❌ WRONG: looks fine, no error, wrong result (males appear!)
SELECT * FROM dim_customer
WHERE  gender = 'Female' AND country = 'France' OR join_date > '2021-01-01';

-- ✅ RIGHT: brackets group the OR choice
SELECT * FROM dim_customer
WHERE  (gender = 'Female')
  AND  ((country = 'France') OR (join_date > '2021-01-01'));
```

**Why the first query fails** *(extra explanation)*: SQL evaluates `AND` **before** `OR`. So it reads as: `(female AND France) OR (joined after 2021)`. Any male who joined after 2021 passes through the second half.

```
  WRONG:  ( female AND France )   OR   ( join_date > 2021 )     <- males sneak in here
  RIGHT:    female   AND   ( France  OR  join_date > 2021 )     <- gender is non-negotiable
```

*Caption: brackets tell SQL which condition is mandatory and which is negotiable.*

⚠️ **Interview trap:** your syntax is perfect, you are nervous, and the result is still wrong. Missing brackets around OR is a classic cause.

### 7.5 LIKE: filter by a pattern

**Requirement:** “all customers whose first name starts with T”. You cannot use `=` because you do not know the whole name. Use `LIKE` with a pattern.

| Wildcard | Meaning |
| --- | --- |
| `%` | **any number** of characters (including none) |
| `_` | **exactly one** character |

```sql
SELECT * FROM dim_customer WHERE first_name LIKE 'T%';        -- starts with T
SELECT * FROM dim_customer WHERE first_name LIKE 'T%y';       -- starts with T, ends with y
SELECT * FROM dim_customer WHERE first_name LIKE 'T__f%y';    -- T, any 2 letters, then f, anything, then y  -> Tiffany
```

```
  Pattern  T  _  _  f  %  y
  Tiffany  T  i  f  f  a n  y
           ^  ^--^  ^   ^----^  ^
           T  two    4th  anything  last letter
              any    is f
```

*Caption: reading the pattern T\_\_f%y against “Tiffany”, piece by piece.*

(extra) More patterns: `'%an%'` = contains “an”; `'%son'` = ends with “son”.

### 7.6 IN: match against a list

*(The presenter introduces this later, in the CTE chapter, but it belongs here.)*

Instead of writing many `OR` conditions, pass a list:

```sql
SELECT * FROM dim_product
WHERE  product_name IN ('Figure Method', 'Huge Change', 'Finally Film');
```

⚠️ **Error you may hit:** using **square brackets** `[...]` gives a syntax error. SQL lists use **round brackets** `( )`.

✅ **Checkpoint:** you can filter by text, number, date, pattern and list, and combine conditions safely.

### Interview Questions

**Q1. What does `SELECT *` do and why is it risky in production?** **A:** It returns every column. In production it wastes I/O and breaks when columns change, so you should select only the columns you need.

**Q2. How do you filter rows, and how many WHERE clauses can one query have?** **A:** With WHERE and a condition. Only one WHERE per statement; combine conditions with AND, OR and brackets.

**Q3. Scenario: a query for “female customers from France or customers who joined after 2021” returns males. Why?** **A:** Operator precedence: AND binds tighter than OR, so without brackets the OR clause lets males through. Add brackets around the OR group.

**Q4. Scenario: your manager wants every customer whose name starts with S and ends with n.** **A:** `WHERE first_name LIKE 'S%n'`.

**Q5. LIKE wildcards `%` vs `_`?** **A:** `%` matches any number of characters; `_` matches exactly one.

**Q6. Scenario: you need rows where the product is one of 50 specific names.** **A:** Use `IN (...)` with a list, or join to a lookup table if the list is large or changes often.

---

## 8. Sorting, Aliases, Grouping, HAVING and the Order of Execution

### 8.1 ORDER BY: sort the result

```sql
SELECT * FROM dim_product ORDER BY unit_price;        -- default = ASC (cheapest first: 11.82)
SELECT * FROM dim_product ORDER BY unit_price DESC;   -- most expensive first: 999.04
SELECT * FROM dim_product ORDER BY unit_price ASC;    -- explicit ASC is more readable
```

- **ASC** = ascending (small to large), the **default**.
- **DESC** = descending (large to small).
- Writing `ASC` explicitly is a good habit.

### 8.2 A first “top N” trick (and its limit)

**Interview question:** “Find the top 3 most expensive products.”

```sql
SELECT *
FROM   dim_product
ORDER BY unit_price DESC
LIMIT  3;
```

This works for “top 3, 5, 10” or “bottom N”. It is **not** the best method, and it cannot answer **“what is the 5th most expensive product?”** For that you use **window functions** (Section 14).

### 8.3 Alias: give columns friendly names

```sql
SELECT product_key,
       product_id,
       product_name AS 'Product Name',   -- rename for display
       category
FROM   dim_product;
```

- `AS` creates a new display name.
- A name **with a space** needs **quotes**; without spaces, you can write `AS product_name_clean`.
- Why: when you deliver data to the business, default column names look ugly. Give them business names.
- Aliases also work for **tables**, which is vital in joins (Section 10).

### 8.3b Aggregate functions

| Function | Returns |
| --- | --- |
| `AVG(col)` | the average |
| `SUM(col)` | the total |
| `MIN(col)` / `MAX(col)` | smallest / largest |
| `COUNT(*)` | number of rows *(extra)* |

### 8.4 GROUP BY: squeeze rows into groups

**Requirement:** “what is the **average price per category**?”

🌟 **Analogy: squeezing a sandwich.** Picture three “Clothing” rows. You squeeze them into **one** row. Whatever column you group by is the **identity** of each squeezed row. For every other column you must tell SQL **how to squeeze** the values: average, total, minimum…

**Visualise it:**

| category | unit\_price |
| --- | --- |
| Clothing | 100 |
| Clothing | 150 |
| Clothing | 200 |
| Sports | 300 |
| Sports | 500 |

```
  GROUP BY category + AVG(unit_price)

  Clothing  100,150,200  --squeeze-->  Clothing  150
  Sports    300,500      --squeeze-->  Sports    400
```

*Caption: five rows collapse into two, one per category, with the average computed inside each group.*

```sql
SELECT   category,
         AVG(unit_price) AS average_price
FROM     dim_product
GROUP BY category;                          -- the squeeze

-- add more squeezes in the same query
SELECT   category,
         AVG(unit_price) AS average_price,
         SUM(unit_price) AS total_price
FROM     dim_product
GROUP BY category;
```

With the real data you get one row per category (Clothing, Home and Kitchen, …) with its average and total.

⚠️ *(extra)* In MySQL 8, every column in SELECT must either be in `GROUP BY` or wrapped in an aggregate function. Otherwise you get an error.

### 8.5 WHERE vs HAVING

**New requirement:** “show only categories whose average price is **above 500**”. Your instinct: use WHERE. **It fails**, because:

> `WHERE` works only on columns that **already exist in the table**. `average_price` is a **calculated** column that does not exist until grouping happens.

The tool for filtering **calculated (aggregated) values** is **`HAVING`** (the “pro version of WHERE”).

```sql
SELECT   category,
         AVG(unit_price) AS average_price
FROM     dim_product
GROUP BY category
HAVING   average_price > 500;        -- filters the groups AFTER they are calculated
```

|  | `WHERE` | `HAVING` |
| --- | --- | --- |
| Filters | **Individual rows** | **Groups** (aggregated results) |
| Works on | Columns stored in the table | Calculated columns, aggregates |
| Runs | **Before** GROUP BY | **After** GROUP BY |
| Can use `AVG()` / `SUM()` directly? | No | Yes |
| Example | `WHERE country = 'France'` | `HAVING AVG(unit_price) > 500` |

🌟 **Analogy:** WHERE is the **bouncer at the door** who checks each person before they enter. HAVING is the **manager** who, after teams are formed, removes teams whose average score is too low.

The presenter’s advice: re-watch this part and practise it about **10 times**. It is tricky, and normal.

### 8.6 The order of execution (a favourite interview question)

The order you **write** a query is **not** the order SQL **runs** it.

| Run order | Clause | What happens | Excel analogy |
| --- | --- | --- | --- |
| 1 | `FROM` | Go to the table | **Open the Excel sheet** |
| 2 | `WHERE` | Filter rows (shrinks the data early) | Apply the filter |
| 3 | `GROUP BY` | Squeeze into groups | Make groups |
| 4 | `HAVING` | Filter the groups | Keep only good groups |
| 5 | `SELECT` | Pick columns, compute expressions and aliases | Choose what to display |
| 6 | `ORDER BY` | Sort | Sort |
| 7 | `LIMIT` | Keep the top N | Show top rows |

**Why WHERE runs before GROUP BY:** filtering first shrinks the data, so there is less to group. That saves computation. Common sense.

```sql
SELECT   category, AVG(unit_price) AS average_price   -- 5
FROM     dim_product                                   -- 1
WHERE    category <> 'Books'                           -- 2
GROUP BY category                                      -- 3
HAVING   average_price > 500                           -- 4
ORDER BY average_price DESC                            -- 6
LIMIT    3;                                            -- 7
```

*(The video’s illustration used a country column that dim\_product does not have, so I swapped in a category filter.)*

**The tricky question the presenter raises:** HAVING (step 4) uses `average_price`, but that alias is created in SELECT (step 5), which runs **later**. How can it work?

- **In MySQL it works** because MySQL is lenient and lets HAVING (and ORDER BY) refer to select aliases.
- **In other databases (for example SQL Server) it fails.** There you must repeat the calculation: `HAVING AVG(unit_price) > 500`.
- So the same code can work in MySQL and fail elsewhere. Know the real order, and write the portable version when in doubt.

✅ **Checkpoint:** you can write a query with WHERE, GROUP BY, HAVING, ORDER BY and LIMIT, and say the seven steps in order.

### Interview Questions

**Q1. What is the logical order of execution of a SQL query?** **A:** FROM, WHERE, GROUP BY, HAVING, SELECT, ORDER BY, LIMIT.

**Q2. WHERE vs HAVING?** **A:** WHERE filters rows before grouping and cannot use aggregates. HAVING filters groups after aggregation and can use aggregate results.

**Q3. Scenario: the manager says “show categories with average price above 500”. Write it.** **A:** `SELECT category, AVG(unit_price) FROM dim_product GROUP BY category HAVING AVG(unit_price) > 500;`

**Q4. Scenario: your query using an alias in HAVING works in MySQL but fails in SQL Server. Why?** **A:** Aliases are created in SELECT, which runs after HAVING. MySQL allows it as an extension; SQL Server follows the standard order, so repeat the aggregate expression in HAVING.

**Q5. Scenario: you must find the 5th most expensive product. Does ORDER BY with LIMIT solve it?** **A:** Not cleanly. `LIMIT` gives the top N, not the Nth, and it mishandles ties. Use a window function such as DENSE\_RANK (Section 14).

**Q6. Why put filters in WHERE rather than HAVING when you can?** **A:** WHERE runs first and reduces the rows before grouping, so the query does less work.

---

## 9. Joins and UNION: Combining Tables

The presenter promises: everyone fears joins, but you will love them after this section.

### 9.1 What is a join?

> A **join** combines rows from **two (or more) tables** into one result by matching a **joining key** (a column they share).

🌟 **Analogy: two class lists.** One list has `roll number + marks`. Another has `roll number + phone number`. You match them by roll number to get one list with marks **and** phone. In Excel you would use VLOOKUP or XLOOKUP. A join is that, in SQL.

You need **at least two** tables, but you can join many.

**Our two demo tables**

`orders`

| order\_id | customer\_id | price |
| --- | --- | --- |
| 1 | 101 | 1000 |
| 2 | 201 | 1100 |
| 3 | 501 | 1200 |

`customers`

| id | name | email |
| --- | --- | --- |
| 101 | Love | aa |
| 201 | An | bb |
| 301 | Lamba | cc |

**Joining key:** `orders.customer_id` = `customers.id`. Notice 501 exists only in orders and 301 only in customers. That makes the four join types easy to tell apart.

```
  orders.customer_id :  101   201   501
  customers.id       :  101   201   301

  INNER  ->  101, 201                      (only matches in BOTH)
  LEFT   ->  101, 201, 501 (right = NULL)  (ALL left rows)
  RIGHT  ->  101, 201, 301 (left = NULL)   (ALL right rows)
  FULL   ->  101, 201, 501, 301            (EVERYTHING)
```

*Caption: which customer ids survive each join type.*

### 9.2 Follow along: create the demo tables

```sql
CREATE TABLE orders (
    order_id    INT,
    customer_id INT,
    price       INT
);
```

⚠️ **Error you will hit:** naming the table `order` fails with a syntax error because **ORDER is a reserved keyword** (it belongs to `ORDER BY`). **Fix:** call it `orders`.

```sql
INSERT INTO orders VALUES (1, 101, 1000), (2, 201, 1100), (3, 501, 1200);

CREATE TABLE customers (
    id    INT,
    name  VARCHAR(50),
    email VARCHAR(100)
);

INSERT INTO customers VALUES (101, 'Love', 'aa'), (201, 'An', 'bb'), (301, 'Lamba', 'cc');
```

Refresh the Schemas panel: `orders` and `customers` appear in **ecom**. Save the script as a join chapter file.

### 9.3 INNER JOIN: only the matches

```sql
SELECT *
FROM       orders    AS o              -- left table, alias o
INNER JOIN customers AS c              -- right table, alias c
        ON o.customer_id = c.id;       -- the joining condition
```

| order\_id | customer\_id | price | id | name | email |
| --- | --- | --- | --- | --- | --- |
| 1 | 101 | 1000 | 101 | Love | aa |
| 2 | 201 | 1100 | 201 | An | bb |

Only 101 and 201 exist in **both** tables. Orders for 501 and customer 301 are dropped.

**Why aliases?** Typing `orders.customer_id` again and again is long. `o` and `c` make code short and readable. They also let you pick columns from a particular table:

```sql
SELECT o.*, c.id          -- all columns of orders, plus only id from customers
FROM orders AS o
INNER JOIN customers AS c ON o.customer_id = c.id;
```

💡 Writing just `JOIN` with no type means **INNER JOIN** by default.

### 9.4 LEFT JOIN: keep every row of the left table

```sql
SELECT *
FROM      orders    AS o
LEFT JOIN customers AS c
       ON o.customer_id = c.id;
```

| order\_id | customer\_id | price | id | name | email |
| --- | --- | --- | --- | --- | --- |
| 1 | 101 | 1000 | 101 | Love | aa |
| 2 | 201 | 1100 | 201 | An | bb |
| 3 | 501 | 1200 | NULL | NULL | NULL |

- **All** orders appear. Order 3 has no matching customer, so the customer columns are `NULL` (“no match found”).
- **How do I know which table is left?** The table written **after `FROM`** is the **left** table. The table written **after `JOIN`** is the **right** table. With a third table, everything built so far becomes the left side and the next table is the right side.
- **LEFT JOIN is the one you will use most of the time.**

### 9.5 RIGHT JOIN: the mirror image

```sql
SELECT *
FROM       orders    AS o
RIGHT JOIN customers AS c
        ON o.customer_id = c.id;
```

| order\_id | customer\_id | price | id | name | email |
| --- | --- | --- | --- | --- | --- |
| 1 | 101 | 1000 | 101 | Love | aa |
| 2 | 201 | 1100 | 201 | An | bb |
| NULL | NULL | NULL | 301 | Lamba | cc |

**Nobody really uses it.** A right join is just a left join with the table order swapped. In real code you will almost always find `LEFT JOIN`. It is a standard, not a hard rule, but you should still know it.

### 9.6 FULL JOIN: everything from both sides

Expected result: all four rows (101, 201, 501 with NULLs, 301 with NULLs).

```sql
SELECT * FROM orders AS o FULL JOIN customers AS c ON o.customer_id = c.id;
-- ❌ Error: MySQL does not support FULL JOIN (and FULL OUTER JOIN also fails)
```

⚠️ **Fun fact:** **MySQL does not support `FULL JOIN`.** Most other databases do. (The word `OUTER` is optional elsewhere: `LEFT OUTER JOIN` = `LEFT JOIN`.) You can get the same result with **UNION**.

### 9.7 UNION: stack two results into one

💡 **Simple English: UNION** = take the results of two queries and **stack them into one result** (removing exact duplicate rows). Both queries must return the **same number of columns** with compatible types.

**Full join workaround = LEFT JOIN + UNION + RIGHT JOIN**

```sql
SELECT o.*, c.*
FROM   orders AS o LEFT JOIN customers AS c ON o.customer_id = c.id

UNION                                -- stacks the two results; NO semicolon between the two queries

SELECT o.*, c.*
FROM   orders AS o RIGHT JOIN customers AS c ON o.customer_id = c.id;
```

| order\_id | customer\_id | price | id | name | email |
| --- | --- | --- | --- | --- | --- |
| 1 | 101 | 1000 | 101 | Love | aa |
| 2 | 201 | 1100 | 201 | An | bb |
| 3 | 501 | 1200 | NULL | NULL | NULL |
| NULL | NULL | NULL | 301 | Lamba | cc |

The matched rows appear in both queries but UNION removes the duplicate, leaving exactly the **full join** result. *(extra: `UNION ALL` keeps duplicates.)*

| Join | Rows returned | Typical use | Frequency |
| --- | --- | --- | --- |
| **INNER** | Only matching rows | “Only customers who ordered” | Common |
| **LEFT** | All left rows + matches | “All orders, with customer details if known” | **Most common** |
| **RIGHT** | All right rows + matches | Same as LEFT with tables swapped | Rare |
| **FULL** | All rows of both | Reconciling two datasets | Not in MySQL; use UNION |

✅ **Checkpoint:** you can predict the result of each join before running it (the presenter’s tip: visualise it).

### Interview Questions

**Q1. Explain INNER, LEFT, RIGHT and FULL joins.** **A:** INNER returns only rows with matches in both tables. LEFT returns all rows from the left table plus matching rows from the right (NULL where none). RIGHT is the mirror. FULL returns all rows from both tables, matched where possible.

**Q2. Which join is used most in practice, and why?** **A:** LEFT JOIN. You usually have a main table (the “left”) and want to enrich it with other data without losing rows.

**Q3. Scenario: MySQL does not support FULL JOIN. How do you get one?** **A:** `LEFT JOIN` query `UNION` `RIGHT JOIN` query.

**Q4. Scenario: you need orders that have no matching customer.** *(extra)* **A:** Left join orders to customers and keep rows where the customer key is NULL: `... LEFT JOIN customers c ON o.customer_id = c.id WHERE c.id IS NULL;`.

**Q5. Scenario: after a join, your row count is larger than the left table. Why?** *(extra)* **A:** The right table has multiple rows per key (a one-to-many relationship), so each left row is repeated. Check key uniqueness and aggregate or de-duplicate the right side before joining.

**Q6. Scenario: a join returns nothing even though the ids look identical.** *(extra)* **A:** The join columns may have different data types (for example text vs integer) or hidden spaces. Cast both sides to the same type (see CAST in Section 11).

**Q7. UNION vs UNION ALL?** *(extra)* **A:** UNION removes duplicate rows; UNION ALL keeps everything and is faster.

---

## 10. DML: INSERT, UPDATE and DELETE (Changing Data)

You already used `INSERT`. DML is easy, and as a data professional you mostly need **UPDATE** and sometimes **DELETE**. Remember: **DML changes the data; DDL changes the structure.**

🌟 **Analogy: a phone contacts app.** INSERT = add a contact. UPDATE = edit a contact. DELETE = remove a contact.

### 10.1 UPDATE: change existing values

**Step 1. Look at the data**

```sql
SELECT * FROM customers;
```

**Step 2. Update one row** (change the name of customer 101 to Sam)

```sql
UPDATE customers          -- which table
SET    name = 'Sam'       -- what to change
WHERE  id = 101;          -- which rows (ALWAYS include this)
```

⚠️ **Danger:** without `WHERE`, **every row** gets the new value.

⚠️ **Error you will hit (MySQL Workbench safe mode, Error 1175):** *“You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column.”* It also appears if your WHERE uses a **non-key** column (such as `email`).

**How the presenter fixed it**

1. In Workbench choose **Edit → Preferences**.
2. Open **SQL Editor** and scroll down.
3. **Untick** the **Safe Updates** option. Click **OK**.
4. **Save** your file, **close the connection** and **reconnect** (the setting applies to new sessions).
5. Run the UPDATE again. It now reports **1 row(s) affected**.

*(extra)* A quicker per-session alternative: `SET SQL_SAFE_UPDATES = 0;`. And note the safe mode exists to **protect you** from wiping a whole table by accident; many teams keep it on.

**Step 3. Check**

```sql
SELECT * FROM customers;      -- id 101 now shows Sam instead of Love
```

### 10.2 DELETE: remove rows

```sql
DELETE FROM customers
WHERE  email = 'aa';          -- deletes only the row(s) with email aa

SELECT * FROM customers;      -- that record is gone
```

⚠️ `DELETE FROM customers;` with **no WHERE deletes all rows**. Do not run it by accident.

🎯 **Safe habit** *(extra)*: before an UPDATE or DELETE, run the same condition as a SELECT first (`SELECT * FROM customers WHERE email = 'aa';`) to see exactly which rows you are about to touch.

### 10.3 DML summary

| Command | Purpose | Skeleton | Danger |
| --- | --- | --- | --- |
| `INSERT` | Add rows | `INSERT INTO t VALUES (...);` | Wrong column order |
| `UPDATE` | Change values | `UPDATE t SET col = v WHERE ...;` | **No WHERE changes everything** |
| `DELETE` | Remove rows | `DELETE FROM t WHERE ...;` | **No WHERE deletes everything** |
| `SELECT` | Read (DQL, often grouped with DML) | `SELECT ... FROM t;` | None |

|  | `DELETE` | `TRUNCATE` | `DROP` |
| --- | --- | --- | --- |
| Family | DML | DDL | DDL |
| Removes | Selected or all rows | All rows | The whole table |
| WHERE allowed? | **Yes** | No | No |
| Structure kept? | Yes | Yes | **No** |

✅ **Checkpoint:** customer 101 is renamed Sam, then the row with email aa is deleted, and you checked both with SELECT.

### Interview Questions

**Q1. DML commands?** **A:** INSERT, UPDATE and DELETE (SELECT is DQL but often grouped in). They change or read the data, not the structure.

**Q2. Scenario: you ran `UPDATE customers SET name = 'Sam';` with no WHERE. What happened and how do you prevent it?** **A:** Every row’s name became Sam. Prevent it by always writing WHERE, previewing with a SELECT, keeping safe-update mode on, and wrapping risky changes in a transaction you can roll back *(extra)*.

**Q3. Scenario: MySQL Workbench refuses your UPDATE with Error 1175. Why?** **A:** Safe update mode requires the WHERE clause to use a key column. Either filter on the primary key, or (if you accept the risk) turn off Safe Updates in Preferences and reconnect.

**Q4. DELETE vs TRUNCATE?** **A:** DELETE is DML, can use WHERE and removes selected rows. TRUNCATE is DDL, removes all rows quickly and keeps the structure. Neither removes the table (that is DROP).

**Q5. Scenario: you must correct 10,000 customer emails using values in another table.** *(extra)* **A:** Use an UPDATE with a JOIN to the source table, test it with a SELECT first, and run it inside a transaction.

---

## 11. Column Transformations: Numeric, Date, CAST, String and CASE WHEN

💡 **Simple English: transformation** = changing the values in a column while you read them (the table itself is **not** changed). This is the area where you can really show your skills. The presenter groups them into **numeric, date, string and conditional** transformations.

His honest advice:

- There are **infinite** functions, and every SQL server names them a little differently. You cannot cover them all.
- Make a **pinky promise** to keep exploring more functions by solving more questions. After this course, try **HackerRank easy questions** first, then **LeetCode** (a step harder), and read the solutions to discover new functions.
- Save this chapter as a new script file (the presenter calls it chapter 6).

### 11.1 Numeric transformations

**Business scenario:** the manager says, “we are running a sale with **10% off**, and we also want to show the price with a flat **$10 tax**”.

🌟 **Analogy:** a calculator in a shop. Prices on the shelf stay the same; the till computes the discounted price when you scan.

```sql
SELECT
    unit_price,
    unit_price * 0.90        AS discounted_price,   -- 10% off = multiply by 0.90
    unit_price + 10          AS taxed_price,        -- flat $10 tax
    unit_price / 10          AS fractioned_price,   -- divide
    ROUND(unit_price, 1)     AS rounded_price,      -- round to 1 decimal
    unit_price * unit_price  AS multiplied_price    -- two columns can be multiplied too
FROM dim_product;
```

**Worked example for one row** *(my arithmetic)*

| unit\_price | discounted\_price | taxed\_price | fractioned\_price | rounded\_price | multiplied\_price |
| --- | --- | --- | --- | --- | --- |
| 11.82 | 10.638 | 21.82 | 1.182 | 11.8 | 139.7124 |

- If you have the **formula**, you can write it as a transformation: add, subtract, multiply, divide.
- `ROUND(x, n)` rounds to **n** decimal places.
- You can combine two different columns, for example `unit_price * quantity` *(extra)*.

| Need | Write |
| --- | --- |
| X% discount | `price * (1 - X/100)` (10% off = `price * 0.90`) |
| Add tax | `price + tax` or `price * 1.08` |
| Round | `ROUND(x, 2)` |
| Whole number down / up *(extra)* | `FLOOR(x)` / `CEIL(x)` |

### 11.2 Date transformations

Date handling is the **backbone** of analysis and data engineering. You cannot “master” it; you get good by exploring. Use `dim_date` (or any table with a date column) to practise.

**A. Get the current date and time**

```sql
SELECT date,
       NOW()             AS 'current time stamp',   -- date + time in YOUR server time zone
       UTC_DATE()        AS utc_date,               -- today's date in UTC
       UTC_TIME()        AS utc_time,
       UTC_TIMESTAMP()   AS utc_timestamp           -- date + time in UTC
FROM   dim_date;
```

⚠️ **Error you will hit:** `AS current timestamp` gives a syntax error because **CURRENT\_TIMESTAMP is a reserved keyword**. Fix: put the alias in **quotes** (`AS 'current time stamp'`) or use underscores.

- `NOW()` shows **your** local time. The presenter’s was 3 hours different from UTC because of his time zone.
- **In the real world, prefer UTC**: it is standard, so queries give the same answer whether someone runs them from India or the US.

**B. Extract parts of a date**

```sql
SELECT date,
       YEAR(date)       AS year_no,
       MONTH(date)      AS month_no,
       DAY(date)        AS day_no,
       DAYOFWEEK(date)  AS week_day,    -- Sunday = 1 ... Saturday = 7
       DAYNAME(date)    AS day_name     -- 'Saturday'
FROM   dim_date;
```

| date | YEAR | MONTH | DAY | DAYOFWEEK | DAYNAME |
| --- | --- | --- | --- | --- | --- |
| 2023-10-14 | 2023 | 10 | 14 | 7 | Saturday |

⚠️ **Week numbering differs by tool and region.** `DAYOFWEEK()` counts **Sunday as 1**. `WEEKDAY()` *(extra)* counts **Monday as 0**. Always test which convention your function uses.

**C. Keep only the date from a timestamp**

```sql
SELECT DATE(UTC_TIMESTAMP());     -- drops the time part
```

**D. Add or subtract days**

```sql
SELECT date,
       ADDDATE(date, 2)  AS plus_2_days,    -- 14th -> 16th
       SUBDATE(date, 2)  AS minus_2_days    -- 14th -> 12th
FROM   dim_date;
```

⚠️ The presenter first tried `DATE_ADD(date, 2)`, which failed. In MySQL `DATE_ADD` needs the long form `DATE_ADD(date, INTERVAL 2 DAY)`; `ADDDATE(date, 2)` takes a plain number of days. Other databases name this differently (SQL Server uses `DATEADD`). **Every SQL server handles dates differently.**

**E. Difference between two dates**

```sql
SELECT date,
       DATEDIFF(NOW(), date) AS total_days    -- days between the date and today
FROM   dim_date;
```

Example from the video: 14 Oct 2023 to 16 Oct 2025 = **733 days** (almost two years).

**Why it matters (business scenario):** “Show all orders **older than 30 days**.” The answer is **dynamic**, so it keeps working every day:

```sql
SELECT * FROM fact_sales
WHERE  DATEDIFF(NOW(), order_date) > 30;     -- order_date is a hypothetical column name
```

**F. Convert text to a date: CAST**

```sql
SELECT CAST('2025-01-01' AS DATETIME);       -- 2025-01-01 00:00:00
```

The text becomes a real datetime and a **time part is added automatically**. This is **type casting**.

**G. Format a date: DATE\_FORMAT**

```sql
SELECT date,
       DATE_FORMAT(date, '%W %M %e, %Y') AS converted_date   -- Saturday October 14, 2023
FROM   dim_date;
```

| Pattern | Meaning | Example |
| --- | --- | --- |
| `%Y` | 4-digit year | 2023 |
| `%y` | 2-digit year | 23 |
| `%m` | month number | 10 |
| `%M` | month name | October |
| `%b` | short month name | Oct |
| `%d` / `%e` | day (zero-padded / not) | 14 |
| `%W` | weekday name | Saturday |
| `%a` | short weekday name | Sat |
| `%H` `%i` `%s` | hour (24h), minute, second | 16 05 09 |

*(The transcript does not read out the exact pattern used; `%W %M %e, %Y` reproduces the output shown.)*

The presenter’s big tip: **do not memorise patterns.** Open the **MySQL documentation** (Date and Time Functions) and copy what you need. Patterns differ per server and per requirement, and “you are not a machine”; you live in an era where documentation is a click away.

### 11.3 Type casting (CAST)

💡 **Simple English: casting** = converting a value from one data type to another.

**Why you need it (the most common scenario):** **joins**. If `customer_key` is an **integer** in one table and **text** in another, the join will not match, because **data types must be exactly the same**. You cast one side to match the other.

```sql
-- integer -> text
SELECT customer_key,
       CAST(customer_key AS CHAR) AS customer_key_text
FROM   dim_customer;
```

⚠️ **Error you will hit:** `CAST(customer_key AS VARCHAR(1000))` fails in MySQL. **Use `CHAR`** (the presenter switched to it and it worked).

```sql
-- text -> integer (extra: the right MySQL word is SIGNED)
SELECT CAST('123' AS SIGNED);
```

⚠️ In the video, a nested cast using `AS INT` errored and the presenter concluded the column was already an integer. *(Extra: the real cause is that **MySQL’s CAST does not accept `INT`**; use `SIGNED` or `UNSIGNED`.)*

### 11.4 String transformations

SQL has **endless** string functions. These are the bread and butter. Practise on `dim_customer`.

**Worked example: the word `France`**

| Function | Example | Result |
| --- | --- | --- |
| `LENGTH(x)` | `LENGTH('France')` | 6 |
| `LOWER(x)` | `LOWER('France')` | france |
| `UPPER(x)` | `UPPER('France')` | FRANCE |
| `LEFT(x, n)` | `LEFT('France', 3)` | Fra |
| `RIGHT(x, n)` | `RIGHT('France', 3)` | nce |
| `SUBSTRING(x, start, n)` | `SUBSTRING('France', 2, 3)` | ran |
| `REPLACE(x, old, new)` | `REPLACE('France', 'a', 'o')` | Fronce |
| `REVERSE(x)` | `REVERSE('France')` | ecnarF |
| `REPEAT(x, n)` | `REPEAT('Fra', 2)` | FraFra |

**Combine two columns: CONCAT**

```sql
SELECT CONCAT(first_name, last_name)          AS glued,      -- ToddSmith (no space!)
       CONCAT(first_name, ' ', last_name)     AS full_name   -- Todd Smith
FROM   dim_customer;
```

In the real world you add a **separator** (space, hyphen, underscore). In Excel you would use `=CONCAT(...)`; here you can pass as many columns as you like.

**CONCAT\_WS: say the separator once**

```sql
SELECT CONCAT_WS(' ', first_name, last_name, country) AS full_info   -- WS = With Separator
FROM   dim_customer;
```

If you glue five columns with spaces using CONCAT you must type `' '` four times. `CONCAT_WS` takes the separator **once**.

**Size, case and slicing**

```sql
SELECT country,
       LENGTH(country)             AS country_size,    -- number of characters (bytes, strictly)
       LOWER(city)                 AS city_lower,
       UPPER(city)                 AS city_upper,
       SUBSTRING(email, 1, 4)      AS first_4,         -- start at position 1, take 4 letters
       SUBSTRING(email, 1, 6)      AS first_6,
       LEFT(country, 3)            AS left_3,
       RIGHT(country, 3)           AS right_3,
       REVERSE(country)            AS reversed,
       REPEAT(first_name, 2)       AS name_twice       -- ToddTodd
FROM   dim_customer;
```

- `SUBSTRING(email, 1, 4)` on `richard@mail.com` returns `rich`. Position counting **starts at 1**.
- `LENGTH` counts bytes; use `CHAR_LENGTH` for characters if you have accented letters *(extra)*.
- **No `PROPER()` in MySQL** (the “Title Case” function from Excel). You must combine `UPPER`, `LOWER` and `SUBSTRING`. Not everything exists everywhere, so explore.

**REPLACE: the data-cleaning favourite**

```sql
SELECT email,
       REPLACE(email, '@', '%') AS email_clean     -- swap every @ for %
FROM   dim_customer;
```

Use it whenever data arrives with **unwanted characters**. (extra: `TRIM(x)` removes spaces at both ends.)

🌟 **Analogy:** string functions are like **scissors, glue and a highlighter** for text: cut a piece (SUBSTRING, LEFT, RIGHT), stick pieces together (CONCAT), tidy the case (LOWER, UPPER) and fix mistakes (REPLACE).

### 11.5 Conditional logic: CASE WHEN

Similar to **IF** in Excel.

**Business scenario:** the retail manager wants every product tagged as **Affordable** (up to 100), **Normal** (100 to 200) or **Expensive** (above 200).

```sql
SELECT product_key, product_name, category, unit_price,
       CASE
           WHEN unit_price <= 100 THEN 'Affordable'                     -- condition 1
           WHEN unit_price <= 200 THEN 'Normal'                         -- condition 2
           ELSE 'Expensive but not for you!'                            -- everything else
       END AS price_category                                            -- always finish with END
FROM dim_product;
```

```
  unit_price = 8.97   ->  <= 100 ?  YES  -> 'Affordable'   (stop)
  unit_price = 170    ->  <= 100 ?  no
                          <= 200 ?  YES  -> 'Normal'       (stop)
  unit_price = 650    ->  <= 100 ?  no
                          <= 200 ?  no   -> ELSE 'Expensive but not for you!'
```

*Caption: SQL tests the WHEN conditions from top to bottom and stops at the first true one. That is why the second WHEN only needs `<= 200`: anything at or below 100 was already caught.*

**Level 2 challenge:** tag prices **only for Clothing**; for any other category print a message with the category name.

```sql
SELECT product_name, category, unit_price,
       CASE
           WHEN unit_price <= 100 AND category = 'Clothing' THEN 'Affordable'
           WHEN unit_price <= 200 AND category = 'Clothing' THEN 'Normal'
           WHEN category = 'Clothing'                      THEN 'Expensive but not for you!'
           ELSE CONCAT('Not for ', category)               -- uses CONCAT from the string section
       END AS price_category
FROM dim_product;
```

Result: Clothing rows get a price tag, other rows show text like “Not for Home and Kitchen” or “Not for Sports”. (The ELSE could simply return `category` instead.)

🎯 **Homework from the presenter:** write **three conditionals of your own**. First behave like a **business manager** and invent the requirement (for example “label customers New or Loyal by join date”). Then switch roles and write the SQL.

✅ **Checkpoint:** you can compute a discounted price, extract the year from a date, build a full name, and label rows with CASE WHEN.

### Interview Questions

**Q1. How do you calculate a price with 10% discount in SQL?** **A:** `unit_price * 0.90 AS discounted_price`, optionally wrapped in `ROUND(..., 2)`.

**Q2. NOW() vs UTC\_TIMESTAMP()?** **A:** NOW() returns the server’s local date-time; UTC\_TIMESTAMP() returns UTC. Data engineering prefers UTC for consistency across time zones.

**Q3. Scenario: “show all orders older than 30 days”, without hard-coding a date.** **A:** `WHERE DATEDIFF(NOW(), order_date) > 30` (or compare to `DATE_SUB(NOW(), INTERVAL 30 DAY)`), so it stays correct every day.

**Q4. Scenario: your join returns zero rows although both tables have customer key 1. What do you check?** **A:** Data types. One key may be text and the other an integer. Cast one side (for example `CAST(key AS CHAR)`) so they match.

**Q5. CONCAT vs CONCAT\_WS?** **A:** CONCAT joins values as they are; CONCAT\_WS joins them with a separator you specify once, which is shorter when combining many columns.

**Q6. Scenario: email addresses arrive with unwanted characters. How do you clean them?** **A:** Use REPLACE (and TRIM) in the transformation step to swap or remove the characters, then validate with a pattern check.

**Q7. Scenario: your CASE WHEN labels a 150-price product as Affordable. What is wrong?** **A:** The conditions are evaluated top to bottom and the first true one wins, so a wrongly ordered or overly broad first condition catches it. Order conditions from most specific to most general.

**Q8. Why can the same date code fail on another database?** **A:** Date and string function names and behaviour differ between MySQL, SQL Server and PostgreSQL. Check that engine’s documentation before porting code.

---

## 12. Window Functions

The presenter calls this the most hyped and most feared topic, and the most important one for interviews **and** real development. Window functions are the bread and butter of financial organisations and of KPI dashboards (rankings, running totals, moving averages). Be serious, but have fun.

### 12.1 The big idea

> A **window function** performs a calculation **across a set of related rows** but **keeps every row** in the result. An **aggregate with GROUP BY** squeezes rows into fewer rows.

🌟 **Analogy: the school report.**

- **GROUP BY** is the **principal’s summary sheet**: one line per class, “Class 10: average 72”. The individual students disappear.
- A **window function** is the **report card**: each student’s own marks, **with the class average printed next to them**. Nobody disappears.

```
  GROUP BY (squeezes)                    WINDOW FUNCTION (keeps all rows)

  name  marks                            name  marks  class_avg
  Aman   90   ----> class | avg         Aman   90     80
  Riya   70          10A   | 80          Riya   70     80
  Sam    80                             Sam    80     80
  (3 rows become 1)                     (3 rows stay 3, with one new column)
```

*Caption: same calculation, different shape of result.*

### 12.2 Anatomy of a window function

```sql
function_name(column)  OVER (
        PARTITION BY ...      -- optional: restart the calculation for each group
        ORDER BY ...          -- optional: the order of rows inside the window
        ROWS BETWEEN ...      -- optional: the frame (which neighbouring rows to include)
)
```

| Part | Job | Analogy |
| --- | --- | --- |
| `OVER (...)` | **Turns** an ordinary function into a window function | “Do this across the rows” |
| `PARTITION BY` | Splits rows into independent groups; the calculation **restarts** in each | Separate class registers |
| `ORDER BY` | Sorts rows inside the window; needed for rankings and running totals | Line up by marks |
| Frame (`ROWS BETWEEN`) | Chooses which rows around the current row take part | The size of the sliding window |

### 12.3 Aggregates as windows

**Step 1. The old way (squeezes)**

```sql
SELECT AVG(unit_price) FROM dim_product;      -- one row: about 495.8
```

**Step 2. New requirement:** “show the same table, with the average price **in front of every row**.” After a GROUP BY you would have one row, so you need a window function.

```sql
SELECT *,
       AVG(unit_price) OVER () AS avg_price      -- empty OVER () = the whole table is one window
FROM   dim_product;
```

*(Extra: the presenter reaches the same result through frames, shown in 12.4.)*

**Step 3. Running total (running sum)**

```sql
SELECT product_name, launch_date, unit_price,
       SUM(unit_price) OVER (ORDER BY launch_date) AS running_total
FROM   dim_product;
```

**Worked example (small data)** *(extra numbers)*

| launch\_date | unit\_price | running\_total |
| --- | --- | --- |
| 2023-01-01 | 100 | 100 |
| 2023-01-02 | 50 | 150 |
| 2023-01-03 | 80 | 230 |
| 2023-01-04 | 120 | 350 |

The second row’s 150 is **not** that day’s amount. It is 100 + 50. Each row adds the current value to everything before it. This is the “what have we earned so far?” view. **Order matters**: the presenter first ordered by `unit_price` (a meaningless running total), then switched to `launch_date`, which tells a time story.

**Step 4. Running (moving) average**

```sql
SELECT product_name, launch_date, unit_price,
       AVG(unit_price) OVER (ORDER BY launch_date) AS running_avg
FROM   dim_product;
```

### 12.4 Frames: how many neighbouring rows count?

🌟 **Analogy:** a **sliding magnifying glass** over a table. The frame says how far left and right of the current row the glass reaches.

```
  rows:     r1    r2    r3    [r4]   r5    r6
                              ^current row
  UNBOUNDED PRECEDING ... CURRENT ROW   ->  r1 r2 r3 r4              (running total)
  2 PRECEDING ... CURRENT ROW           ->     r2 r3 r4              (3-row moving window)
  UNBOUNDED PRECEDING ... UNBOUNDED FOLLOWING -> r1 r2 r3 r4 r5 r6   (everything)
```

*Caption: a frame is a range of rows around the current one.*

| Frame boundary | Meaning |
| --- | --- |
| `UNBOUNDED PRECEDING` | from the very first row |
| `n PRECEDING` | n rows before the current row |
| `CURRENT ROW` | stop at the current row |
| `n FOLLOWING` | n rows after the current row |
| `UNBOUNDED FOLLOWING` | until the very last row |

```sql
-- Same as the default running total (the presenter shows both give identical results)
SELECT unit_price,
       SUM(unit_price) OVER (ORDER BY launch_date
                             ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total
FROM   dim_product;

-- Keep going to the end: the grand total on every row
SELECT unit_price,
       SUM(unit_price) OVER (ORDER BY launch_date
                             ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS grand_total
FROM   dim_product;

-- (extra) 3-row moving average
SELECT unit_price,
       AVG(unit_price) OVER (ORDER BY launch_date
                             ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS moving_avg_3
FROM   dim_product;
```

The presenter’s explanation: with **no frame defined**, SQL picks a **default** that starts at the first row and **stops at the current row**. Tell it “do not stop at the current row” (`UNBOUNDED FOLLOWING`) and every row sees the total. He calls frame manipulation a **pro-level concept**, so do not worry if you need several passes.

⚠️ *(extra nuance)*: the true default when you use ORDER BY is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`, which treats rows with **equal ORDER BY values as one group**. `ROWS` counts physical rows. With unique values they match.

### 12.5 Ranking functions: ROW\_NUMBER, RANK, DENSE\_RANK

🌟 **Analogy: a race.** Two runners tie for silver.

- **ROW\_NUMBER**: gives them different positions anyway (2nd and 3rd). It **ignores ties**.
- **RANK**: both are 2nd, and the next runner is **4th** (the bronze position is skipped).
- **DENSE\_RANK**: both are 2nd, and the next runner is **3rd** (no gap).

**Concept example: scores 95, 90, 90, 80 (highest first)**

| score | ROW\_NUMBER | RANK | DENSE\_RANK |
| --- | --- | --- | --- |
| 95 | 1 | 1 | 1 |
| 90 | 2 | 2 | 2 |
| 90 | 3 | 2 | 2 |
| 80 | 4 | **4** | **3** |

- **ROW\_NUMBER**: always 1, 2, 3, 4. Never repeats.
- **RANK**: same value, same rank, then **skips** numbers.
- **DENSE\_RANK**: same value, same rank, **no skipping**.

```sql
SELECT product_name, category, unit_price,
       ROW_NUMBER() OVER (ORDER BY unit_price) AS row_num,
       RANK()       OVER (ORDER BY unit_price) AS rank_no,
       DENSE_RANK() OVER (ORDER BY unit_price) AS dense_rank_no
FROM   dim_product;
```

⚠️ `RANK` is a **reserved word** in MySQL 8. The presenter wraps the alias in quotes; using a different alias such as `rank_no` avoids the problem.

**What the video’s real data showed** (ascending prices; two products at 892.75)

| unit\_price | ROW\_NUMBER | RANK | DENSE\_RANK |
| --- | --- | --- | --- |
| 891.86 | 454 | 454 | 454 |
| 892.75 | 455 | 455 | 455 |
| 892.75 | 456 | **455** | **455** |
| 893.80 | 457 | **457** | **456** |

Rank jumps to 457 because it counts the two tied rows before moving on. Dense rank continues with the very next number, 456.

**PARTITION BY: restart the counting for each group**

```sql
SELECT category, product_name, unit_price,
       DENSE_RANK() OVER (PARTITION BY category ORDER BY unit_price) AS dense_rank_no
FROM   dim_product;
```

The ranking runs 1, 2, 3… for the first category (Books), then **resets to 1** when the category changes to Clothing, and so on. Whenever PARTITION BY sees a new value, it starts a fresh count.

💡 For “most expensive first” add `DESC`: `ORDER BY unit_price DESC`. The video’s examples sort ascending, so rank 1 is the **cheapest**.

⚠️ **Why you cannot filter by a window result in WHERE** *(extra)*: window functions are evaluated **after** WHERE, so `WHERE rank_no = 5` fails. You wrap the query in a subquery or CTE (Sections 13 and 14).

✅ **Checkpoint:** for scores 100, 90, 90, 80 you can say ROW\_NUMBER, RANK and DENSE\_RANK values without running anything.

### Interview Questions

**Q1. Window function vs aggregate function?** **A:** An aggregate with GROUP BY collapses rows into one row per group. A window function calculates across related rows but returns a value for every row, so no rows are lost.

**Q2. What do PARTITION BY and ORDER BY do inside OVER?** **A:** PARTITION BY splits the data into groups and restarts the calculation per group. ORDER BY orders rows within each partition, which rankings and running totals need.

**Q3. ROW\_NUMBER vs RANK vs DENSE\_RANK?** **A:** ROW\_NUMBER gives unique sequential numbers even for ties. RANK gives ties the same rank and then skips numbers. DENSE\_RANK gives ties the same rank and does not skip.

**Q4. Scenario: the finance team wants a running total of daily revenue.** **A:** `SUM(revenue) OVER (ORDER BY day)`, optionally with `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`.

**Q5. Scenario: the team wants a 7-day moving average.** *(extra)* **A:** `AVG(revenue) OVER (ORDER BY day ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)`.

**Q6. Scenario: `WHERE rank_no = 3` throws an error. Why and how do you fix it?** **A:** Window functions are computed after WHERE, so the alias does not exist yet. Compute the rank in a subquery or CTE, then filter in the outer query.

**Q7. Scenario: your window query fails with a syntax error on `SUM(x) (ORDER BY d)`.** **A:** The `OVER` keyword is missing. It must be `SUM(x) OVER (ORDER BY d)`.

---

## 13. Subqueries and CTEs: Multi-Step Queries

The presenter’s mantra: **you cannot transform everything in one go**. Real requirements need several steps, so you need **queries inside queries**.

### 13.1 Subquery: a query inside another query

🌟 **Analogy: Russian nesting dolls**, or asking a shopkeeper “what is your average price?” and then choosing every item above it. The inner question is answered first; the outer question uses the answer.

**Requirement:** “show products that cost **more than the average price**.”

**Step 1. The manual two-query way**

```sql
SELECT AVG(unit_price) FROM dim_product;                 -- result: 495.7960...
SELECT * FROM dim_product WHERE unit_price > 495;        -- you typed the number by hand
```

It works, but the number is hard-coded and you ran two queries.

**Step 2. Replace the hard-coded value with the query**

```sql
SELECT *
FROM   dim_product
WHERE  unit_price > (SELECT AVG(unit_price) FROM dim_product);   -- the subquery
```

```
  1) INNER query runs first          2) OUTER query uses the answer
     SELECT AVG(unit_price) ...  -->    SELECT * ... WHERE unit_price > 495.79
```

*Caption: execution order for a subquery. Inner first, outer second. The value is no longer hard-coded.*

**Subqueries can sit almost anywhere**

| Position | The subquery returns | Example |
| --- | --- | --- |
| `WHERE x > (subquery)` | one value | above average |
| `WHERE x IN (subquery)` *(extra)* | a list | in these categories |
| `FROM (subquery) AS t` | **a table** | treat the result as a table |

### 13.2 A subquery as a table (derived table)

```sql
SELECT *
FROM (
        SELECT *
        FROM   dim_product
        WHERE  unit_price > (SELECT AVG(unit_price) FROM dim_product)
     ) AS subquery_table                      -- an alias is REQUIRED
WHERE product_name = 'Figure Method';
```

⚠️ **Error you will hit:** *“Every derived table must have its own alias.”* If a subquery sits in FROM, you must give it a name (`AS subquery_table`).

Read it from the **inside out**:

1. Innermost: the average price (a number).
2. Middle: all products above that average (a table, which we named `subquery_table`).
3. Outer: from that table, keep only “Figure Method”.

The presenter’s point: if you had been shown three nested SELECTs at the start you would have been scared. Now you know exactly what is happening.

### 13.3 CTE: the neater cousin

💡 **Simple English: CTE** = **C**ommon **T**able **E**xpression. A **named, temporary result** you define at the top with `WITH` and then use like a table. It lives only for that one statement.

```sql
WITH cte_table AS (                                   -- name it, then describe it
    SELECT *
    FROM   dim_product
    WHERE  unit_price > (SELECT AVG(unit_price) FROM dim_product)
)
SELECT *
FROM   cte_table                                      -- use it like a normal table
WHERE  product_name = 'Figure Method';
```

Same result as the subquery version, but you can read it **top to bottom**.

**Chaining several CTEs** (each can use the ones above it)

```sql
WITH cte_table AS (
    SELECT * FROM dim_product
    WHERE unit_price > (SELECT AVG(unit_price) FROM dim_product)
),                                                    -- comma between CTEs, and NO second WITH
cte_table_2 AS (
    SELECT * FROM cte_table                           -- reads the previous CTE
    WHERE product_name IN ('Figure Method', 'Huge Change', 'Finally Film')
)
SELECT * FROM cte_table_2
WHERE  product_name = 'Figure Method';                -- returns one row
```

```
  dim_product --> [ cte_table: above average ] --> [ cte_table_2: three names ] --> final SELECT
```

*Caption: each CTE is a building block that the next one reads from.*

⚠️ **Easy mistakes:** writing `WITH` twice; forgetting the comma between CTEs; adding a comma after the last CTE; and (the presenter’s tip) forgetting that each CTE name acts like a **table name**.

**The presenter’s tip for chaining:** forget the original table. Treat each CTE as if it were a normal table in your catalogue.

### 13.4 Subquery vs CTE

|  | **Subquery** | **CTE** |
| --- | --- | --- |
| Where it can be used | **Anywhere**: WHERE (as a value), FROM (as a table), SELECT | Only **as a table** (you cannot use a CTE as a value in a WHERE comparison) |
| Readability | Gets messy when nested 3 or more levels | **Clean, top to bottom** |
| Reuse inside one query | Must repeat the subquery | Name once, use many times *(extra)* |
| Presenter’s habit | Start here | Switch to CTEs after 2 to 3 nested subqueries |

Both are “easy”. Pick the one you find easier first, solve many problems, then learn the other. Choose by need: **performance**, **readability** or **multiple steps**. You can even **mix both** in one query.

✅ **Checkpoint:** you can rewrite “products above the average price” as a subquery and as a CTE.

### Interview Questions

**Q1. What is a subquery?** **A:** A query nested inside another query. The inner query runs first and its result (a value, a list or a table) is used by the outer query.

**Q2. Subquery vs CTE, and when do you choose each?** **A:** A subquery can sit in WHERE, FROM or SELECT; a CTE is a named temporary table defined with WITH. Use subqueries for small one-off steps and CTEs when logic has several steps or needs to be readable and reusable.

**Q3. Scenario: your query fails with “Every derived table must have its own alias”.** **A:** A subquery in FROM needs a name: `... ) AS some_alias`.

**Q4. Scenario: you need two chained CTEs. Write the skeleton.** **A:** `WITH a AS (...), b AS (SELECT ... FROM a) SELECT ... FROM b;` One WITH, commas between CTEs.

**Q5. Scenario: `WHERE price = (SELECT price FROM ...)` fails with “Subquery returns more than 1 row”.** *(extra)* **A:** `=` expects a single value. Use `IN (...)`, or aggregate the subquery to one value (`MAX`, `AVG`).

**Q6. Scenario: a 120-line query with four nested subqueries is unreadable.** **A:** Refactor into CTEs, one logical step per CTE with a meaningful name.

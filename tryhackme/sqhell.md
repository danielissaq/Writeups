# SQHell (TryHackMe)

> A permanent knowledge reference documenting the SQL Injection concepts learned through the TryHackMe SQHell room.
>
> This write-up focuses on understanding the vulnerability from an architectural perspective: how applications create SQL queries, how attackers manipulate query logic, why the vulnerability exists, and how secure engineering prevents it.

---

# 🎯 Room Overview

## Target Category

**Web Application Security**

## Primary Vulnerability

**SQL Injection (SQLi)**

## Vulnerability Classification

**CWE-89 — Improper Neutralization of Special Elements used in an SQL Command**

---

# 🧠 Core Objective

The purpose of SQHell is not simply learning SQL payloads.

The deeper lesson is understanding one fundamental security failure:

> User-controlled input must never be allowed to influence the structure of commands executed by another system.

In SQL Injection, the affected system is a database.

The vulnerability exists because an application incorrectly combines:

```
Trusted SQL Instructions

+

Untrusted User Input

=

Executable Database Command
```

---

# 🏗️ Application Architecture

A vulnerable web application normally follows this flow:

```
                 User
                  |
                  |
                  v
          HTTP Request
                  |
                  v
        +----------------+
        | Web Application|
        |  PHP / Backend |
        +----------------+
                  |
                  |
          Builds SQL Query
                  |
                  v
        +----------------+
        |    Database    |
        | MySQL / SQL DB |
        +----------------+
                  |
                  |
              Results
                  |
                  v
              Web Page
```

The vulnerability occurs when the application allows the user to affect the SQL query before it reaches the database.

---

# ⚙️ Understanding SQL Injection

A database normally receives instructions created by the application.

Example:

```sql
SELECT *
FROM users
WHERE username='admin';
```

The developer intended:

```
Find the user called admin
```

The database understands:

```
Execute this SQL statement
```

The database does not know who created each part of the query.

It only sees SQL.

---

# 🔬 The Root Cause

A vulnerable application may build queries like this:

```php
$query = "SELECT * FROM users WHERE username='$username'";
```

The application expects:

```
username = bob
```

Result:

```sql
SELECT *
FROM users
WHERE username='bob';
```

Everything works.

---

An attacker instead supplies SQL syntax:

```
' OR 1=1 --
```

The application may create:

```sql
SELECT *
FROM users
WHERE username='' OR 1=1 -- ';
```

Now the attacker has changed the logic of the query.

The database evaluates:

```
username equals empty string

OR

true
```

Since:

```
1 = 1
```

is always true, the condition succeeds.

---

# 🧩 SQL Parser Mental Model

The database does not see:

```
Developer Code

+

Attacker Input
```

It sees:

```
One Complete SQL Statement
```

The SQL processing pipeline:

```
Input Received

        |
        v

SQL Tokenization

        |
        v

Syntax Validation

        |
        v

Query Optimization

        |
        v

Database Execution

        |
        v

Returned Result
```

The vulnerability exists because attacker input reaches the parser as SQL syntax.

---

# 🧭 SQHell Attack Methodology

The correct mindset when approaching SQL Injection is not:

> "Which payload should I try?"

The correct mindset is:

> "How is my input being interpreted by the application and database?"

---

# 1. Reconnaissance

The first step is identifying where user input reaches backend processing.

Common locations:

```
Login Forms

Search Fields

URL Parameters

Filters

Cookies

Headers
```

The goal:

```
Find User Input

        ↓

Determine Processing

        ↓

Identify Database Interaction
```

---

# 2. Injection Verification

The next step is confirming whether input affects SQL execution.

A common test is introducing SQL syntax characters.

Example:

```
'
```

Why?

Because SQL strings commonly use quotation marks.

Normal:

```sql
username='admin'
```

Modified:

```sql
username='admin''
```

If the application reacts differently, it indicates that input may be reaching the SQL interpreter.

---

# 3. Understanding Query Manipulation

SQL Injection is not about breaking encryption or bypassing authentication systems directly.

It is about changing the logic of SQL execution.

A normal authentication query:

```sql
SELECT *
FROM users
WHERE username='USER'
AND password='PASSWORD';
```

The application expects:

```
Correct username

AND

Correct password
```

If an attacker changes the logic:

```
Original condition

becomes

Always true condition
```

The database may return unintended results.

---

# 4. Database Discovery

After gaining influence over SQL execution, attackers usually attempt to understand the database structure.

A database contains:

```
Database

 |
 +-- Tables

       |
       +-- Columns

              |
              +-- Records
```

Understanding the structure allows targeted information retrieval.

Attackers do not want random data.

They want:

- User information
- Credentials
- Sensitive records
- Application secrets

---

# 5. SQL UNION Concept

One common SQL Injection technique uses:

```sql
UNION
```

The purpose of UNION:

```
Combine Results From Multiple Queries
```

Example:

Original:

```sql
SELECT name
FROM products;
```

Additional query:

```sql
UNION

SELECT username
FROM users;
```

Conceptually:

```
Application Data

+

Attacker Controlled Data

=

Combined Output
```

Requirements:

- Same number of columns
- Compatible data types
- Valid SQL syntax

---

# 6. Blind SQL Injection Concept

Sometimes applications do not display database output.

Attackers then rely on behaviour differences.

Example:

```
Question:

Does this condition exist?

        |

        v

Application Response Changes
```

Information can be extracted by observing:

- Page differences
- Error behaviour
- Response timing

---

# 🛡️ Defensive Engineering

## 1. Prepared Statements

The strongest defence against SQL Injection is separating SQL instructions from user data.

Unsafe:

```php
$query =
"SELECT *
FROM users
WHERE username='$username'";
```

Secure:

```sql
SELECT *
FROM users
WHERE username = ?
```

The database receives:

```
SQL Structure

+

User Value
```

Separately.

The input cannot become executable SQL.

---

# 2. Least Privilege

Applications should never connect using excessive database permissions.

Bad:

```
Web Application

        |

Database Administrator
```

Better:

```
Web Application

        |

Restricted Database Account
```

If SQL Injection occurs, the impact is limited.

---

# 3. Safe Error Handling

Verbose database errors can reveal:

- Database type
- Query structure
- Table names
- Internal application details

Production systems should log technical errors internally while showing users safe messages.

---

# 4. Input Validation

Validation should confirm expected data.

Example:

Expected:

```
User ID = Integer
```

Reject:

```
Unexpected SQL Syntax
```

Validation improves security, but it should not replace prepared statements.

---

# 🧠 Key Lessons From SQHell

## Lesson 1 — Code and Data Must Stay Separate

The fundamental SQL Injection failure:

```
Data becomes Code
```

Secure design maintains:

```
Code ≠ Data
```

---

## Lesson 2 — Databases Trust Applications

The database is not making a security decision.

It assumes the application sends valid instructions.

The application is responsible for controlling what reaches the database.

---

## Lesson 3 — Payload Memorization Is Not Mastery

Knowing:

```
' OR 1=1 --
```

is not enough.

Real understanding comes from knowing:

- Why the quote matters
- Why the comment matters
- Why the logic changes
- Why the database accepts the query

---

# 🔐 Final Mental Model

Remember SQL Injection like this:

```
Vulnerable Application:

User Input

      |

      v

SQL Query Construction

      |

      v

Database Executes Modified Query


Secure Application:

SQL Query Structure

      |

      v

Database Prepares Query

      +

User Data

      |

      v

Safe Execution
```

---

# 🎓 Final Takeaway

SQHell demonstrates one of the most important lessons in web security:

> A system becomes vulnerable when it allows untrusted users to influence the instructions executed by another system.

SQL Injection is not a database problem.

It is a design failure caused by mixing trusted commands with untrusted input.

The solution is not better filtering.

The solution is secure architecture:

- Prepared statements
- Least privilege
- Proper validation
- Safe error handling
- Clear separation between code and data

---

# 📚 Knowledge Summary

| Concept | Understanding |
|---|---|
| SQL Injection | User input changes SQL execution |
| Root Cause | Mixing commands and data |
| SQL Parser | Interprets the final query received |
| UNION | Combines SQL result sets |
| Blind SQLi | Extracting information through behaviour |
| Prepared Statements | Separating SQL from user data |
| Least Privilege | Reducing impact of compromise |

---

**Repository Purpose:**  
A long-term cybersecurity reference documenting lessons learned from the TryHackMe SQHell room and SQL Injection fundamentals.

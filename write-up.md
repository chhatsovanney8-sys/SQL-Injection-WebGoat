# WebGoat SQL Injection I – Lab Write-up

**Student:** [Your name]  
**Course:** Web Application Security  
**Lab:** WebGoat – SQL Injection I and “Without Password” challenge  
**Testing environment:** WebGoat training lab (`https://lab.0x11.space`)  
**Tools:** Web browser and Burp Suite (used for Labs 6–10)

> **Lab status:** I completed all 10 exercises successfully. There were no failed labs. The “unsuccessful attempts” sections below describe payloads or SQL statements that did not work as intended during testing; they do not mean that an exercise was failed. Keep these examples only if they match what you actually tried.

---

## 1. Introduction

SQL Injection is a web application vulnerability. It happens when an application puts user input directly into an SQL query without handling that input safely. An attacker may change the meaning of the query and make the database perform actions that the application did not intend.

In this practical lab, I studied SQL statements and different SQL Injection techniques in WebGoat. I also used Burp Suite to capture and inspect HTTP requests. The exercises demonstrated possible effects on data confidentiality, data integrity, availability, and authentication.

## 2. Objectives

- Understand basic SQL statements, including `SELECT`, `UPDATE`, `ALTER TABLE`, and `GRANT`.
- Learn the difference between String SQL Injection and Numeric SQL Injection.
- Understand Boolean conditions and SQL comments.
- Learn how stacked queries can change database records.
- Understand how SQL Injection can expose information, change data, remove a table, or bypass a login.
- Use Burp Suite to inspect HTTP requests and responses.
- Identify the root cause, impact, and prevention of each weakness.

## 3. Tools and Environment

| Tool | Purpose |
|---|---|
| WebGoat | Practice SQL Injection in a controlled training environment |
| Burp Suite | Capture and inspect HTTP requests and responses for Labs 6–10 |
| Web browser | Open the WebGoat exercises |

All testing described in this report was performed in the WebGoat training environment for educational purposes.

## 4. Methodology

1. Opened WebGoat and selected the SQL Injection I lessons.
2. Read the instructions and identified the input fields or SQL statement required by each exercise.
3. Entered the SQL statement or test payload for the exercise.
4. Completed Labs 1–5 directly in the WebGoat lesson interface; I did not use Burp Suite for these exercises.
5. Used Burp Suite to inspect and modify HTTP requests for Labs 6–10.
6. Reviewed the response and the result displayed by WebGoat.
7. Saved screenshots of the actual method used for each exercise.

---

# Part 1: SQL Injection I

## Lab 1: Retrieving Data with `SELECT` (Step 2)

### Root cause

This lesson introduces how an SQL `SELECT` query retrieves information from a database. In an insecure application, the problem occurs if user input is inserted directly into the query. The user may then be able to change the search condition and retrieve records beyond the intended result.

### SQL statement used

```sql
SELECT department
FROM employees
WHERE first_name = 'Bob'
AND last_name = 'Franco';
```

### Why the statement works

1. `SELECT department` asks the database to return the `department` column.
2. `FROM employees` tells the database which table contains the data.
3. `WHERE first_name = 'Bob'` selects records with the first name Bob.
4. `AND last_name = 'Franco'` requires the last name to be Franco as well.
5. The database returns the department for the employee matching both conditions.

### Unsuccessful attempt and why it did not work

The original lab notes identify `first_name = Bob` (without single quotes) as an unsuccessful form. A text value normally needs to be written as a quoted SQL string. Without the quotes, the database may treat `Bob` as an identifier rather than as text, causing an SQL error.

### Impact

If an application allows a user to change a `SELECT` condition, an attacker may retrieve records that should not be visible to that user. This can expose private or business information and affect confidentiality.

### Prevention

Use prepared statements or parameterized queries so that input is treated as data, not SQL code. Also give the application database account access only to the information it needs.

### Evidence – WebGoat lesson screenshots

I completed this exercise directly in the WebGoat lesson interface and did not use Burp Suite. Use screenshots from the WebGoat page to show the input or SQL statement and the successful result. Do not label these as Burp Suite request/response evidence.

- `images/lab01-webgoat.png`
- Existing exercise screenshot, if useful: `images/lab1.png`

---

## Lab 2: Changing Data with `UPDATE` (Step 3)

### Root cause

The lesson demonstrates the `UPDATE` command. The security problem occurs when untrusted input can change an update query, or when the query does not restrict which records may be changed. An update without a suitable `WHERE` condition can affect every row in the table.

### SQL statement used

```sql
UPDATE employees
SET department = 'Sales'
WHERE first_name = 'Tobi'
AND last_name = 'Barnett';
```

### Why the statement works

1. `UPDATE employees` selects the table to change.
2. `SET department = 'Sales'` sets the new department value.
3. `WHERE first_name = 'Tobi'` selects the intended employee.
4. `AND last_name = 'Barnett'` adds a second condition to identify the correct employee.
5. Only the row matching both conditions should be updated.

### Unsuccessful attempt and why it did not work

The original lab notes identify removing the `WHERE` clause as an unsafe attempt. It may execute, but it does not achieve a limited update: it changes the department for every employee in the table. This is an incorrect and dangerous result, rather than a safe update of one employee.

### Impact

An attacker may change salaries, product prices, account details, or other important records. Unauthorized changes affect data integrity and may cause financial or operational damage.

### Prevention

Use parameterized queries and validate the input on the server. Restrict database update permissions to the tables and actions that the application genuinely needs.

### Evidence – Burp Suite request and response

I used Burp Suite for this exercise. Add the request showing the relevant input and the response showing the update result. Highlight the changed parameter and the result.

- `images/lab02-request.png`
- `images/lab02-response.png`
- Existing exercise screenshot, if useful: `images/lab2.png`

---

## Lab 3: Changing Table Structure with `ALTER TABLE` (Step 4)

### Root cause

The lesson demonstrates Data Definition Language (DDL). The `ALTER TABLE` command changes a table's structure. A security weakness exists if an application or database account that should only perform normal application tasks is allowed to execute structure-changing commands.

### SQL statement used

```sql
ALTER TABLE employees
ADD phone varchar(20);
```

### Why the statement works

1. `ALTER TABLE employees` identifies the table to change.
2. `ADD phone` tells the database to add a new column named `phone`.
3. `varchar(20)` defines the new column as text with a maximum length of 20 characters.
4. If the command is accepted, the `employees` table contains the new column.

### Unsuccessful attempt and why it did not work

The original lab notes identify `string(20)` as an incorrect data type in this SQL statement. The exercise expects the SQL type `varchar(20)`. Using a type name that the database does not support can cause a syntax or data-type error.

### Impact

If an attacker can execute DDL commands, they may add, change, or remove database columns and tables. This can break application features, expose information, or damage stored data.

### Prevention

Apply the principle of least privilege. The normal web application database account should not have `ALTER` or `DROP` permissions unless they are truly required.

### Evidence – Burp Suite request and response

I used Burp Suite for this exercise. Add the request containing the relevant SQL input and the response confirming the table change or showing the result. Highlight the command and the server result.

- `images/lab03-request.png`
- `images/lab03-response.png`
- Existing exercise screenshot, if useful: `images/lab3.png`

---

## Lab 4: Managing Permissions with `GRANT` (Step 5)

### Root cause

The `GRANT` command manages database permissions. A security weakness exists if an application or low-privileged database account can grant permissions to other users when it should not have that authority.

### SQL statement used

```sql
GRANT ALL PRIVILEGES
ON grant_rights
TO unauthorized_user;
```

### Why the statement works

1. `GRANT ALL PRIVILEGES` requests all privileges supported for the selected database object.
2. `ON grant_rights` identifies the object on which the permissions apply.
3. `TO unauthorized_user` identifies the account that receives the permissions.
4. If the executing database account is allowed to grant those privileges, the database applies the permission change.

### Unsuccessful attempt and why it did not work

The original lab notes identify incorrect SQL syntax, such as placing `TO` in the wrong position, or using an incorrect object name. The database needs the command to follow its expected syntax and refer to a valid object. Otherwise, it rejects the statement.

### Impact

An attacker may grant excessive permissions to an account and increase its access. This can lead to privilege escalation and unauthorized reading or modification of database information.

### Prevention

Follow the least-privilege principle and do not give the application's database account permission to grant privileges unless absolutely necessary. Review database permissions regularly.

### Evidence – Burp Suite request and response

I used Burp Suite for this exercise. Add the request showing the relevant input and the response showing whether the permission change was accepted. Highlight the object name, target account, and result.

- `images/lab04-request.png`
- `images/lab04-response.png`
- Existing exercise screenshot, if useful: `images/lab4.png`

---

## Lab 5: String SQL Injection (Step 9)

### Root cause

The server uses text supplied by the user in an SQL query without safely separating the input from the SQL command. Because the input is treated as part of the query, a user may add SQL syntax and change the original condition.

### Payload used

```sql
' OR '1'='1
```

Example of the resulting query structure:

```sql
SELECT *
FROM user_data
WHERE first_name = 'John'
AND last_name = '' OR '1'='1';
```

### Why the payload works

1. The first single quote closes the original text value.
2. `OR` adds another condition to the query.
3. `'1'='1'` is always true.
4. The added condition can make the query return records that do not match the original search condition.

### Unsuccessful attempt and why it did not work

The original lab notes identify adding an extra single quote at the end of the payload as an unsuccessful attempt. The extra quote may leave the SQL string with unmatched quotation marks, causing a syntax error. The quotes must match the structure of the original query.

### Impact

An attacker may bypass the intended search condition and retrieve information about multiple users. This can expose private data and affect confidentiality.

### Prevention

Use prepared statements or parameterized queries. Do not concatenate user-provided text directly into SQL statements.

### Evidence – Burp Suite request and response

I used Burp Suite for this exercise. Add the request showing the text parameter and the response showing the returned records. Highlight the injected text in the request and the unexpected result in the response.

- `images/lab05-request.png`
- `images/lab05-response.png`
- Existing exercise screenshot, if useful: `images/lab5.png`

---

## Lab 6: Numeric SQL Injection (Step 10)

### Root cause

The server places numeric input, such as a user ID, directly into an SQL query without safely handling it. Numeric fields can also be vulnerable to SQL Injection if the application assumes that the input will always be a number.

### Payloads used

**Login_Count:**

```text
1
```

**User_Id:**

```sql
1 OR 1=1
```

Example of the resulting query structure:

```sql
SELECT *
FROM user_data
WHERE Login_Count = 1
AND userid = 1 OR 1=1;
```

### Why the payload works

1. Burp Suite is used to capture the HTTP request.
2. The normal numeric `userid` value is changed to `1 OR 1=1`.
3. `1=1` is a condition that is always true.
4. SQL evaluates `AND` before `OR`. Therefore, the added `OR 1=1` can make the overall condition true and cause the query to return more records than intended.

### Unsuccessful attempt and why it did not work

The original lab notes identify using a string payload such as `' OR '1'='1` in a field that expects a number as an unsuccessful attempt. The database or application may reject it because the input does not match the expected numeric format, or it may cause a type-conversion or SQL syntax error.

### Impact

An attacker may manipulate numeric parameters such as user IDs, product IDs, or account IDs to bypass search conditions and access records they are not allowed to see.

### Prevention

Use parameterized queries and validate numeric values on the server. If a field expects an integer, reject values that are not valid integers.

### Evidence – Burp Suite request and response

I used Burp Suite for this exercise. Include the actual captured request with the modified `userid` parameter and its matching response. Highlight `userid=1 OR 1=1` and the returned result.

- `images/lab06-request.png`
- `images/lab06-response.png`
- Existing exercise screenshots, if useful: `images/lab6.png`

---

## Lab 7: Compromising Confidentiality (Step 11)

### Root cause

The server uses the `Employee Name` and `Authentication TAN` input fields to build an SQL query directly. If these values are not safely parameterized, an attacker may change the query's conditions and access employee information outside the intended search.

### Payloads used

**Employee Name:**

```sql
Smith' OR '1'='1
```

**Authentication TAN:**

```sql
3SL99A' OR '1'='1
```

The lesson's query uses conditions similar to:

```sql
SELECT *
FROM employees
WHERE last_name = '...'
AND auth_tan = '...';
```

### Why the payload works

1. Each single quote closes the original text value in its input field.
2. `OR '1'='1` adds a condition that is always true.
3. When the input changes the relevant conditions, the query may return employee records outside the intended search.
4. The lesson demonstrates that sensitive information, including employee salaries and Authentication TAN values, may be exposed.

### Unsuccessful attempt and why it did not work

The original lab notes identify injecting only into `Employee Name` while leaving an incorrect `Authentication TAN` as an unsuccessful attempt. The query still contains an `AND` condition. If the TAN condition remains false, the whole condition may still fail to return the expected records.

### Impact

This weakness affects confidentiality. An attacker may access private employee information, including salaries, Authentication TAN values, and other personal data stored in the database.

### Prevention

Use parameterized queries for every input field and perform authentication checks on the server. Give the application access only to the records it needs.

### Evidence – Burp request and response

Add the request showing both relevant input fields and the response showing the exposed employee information. Highlight both parameters and the sensitive information in the response. Hide unrelated personal information if it is not needed for the assignment.

- `images/lab07-request.png`
- `images/lab07-response.png`
- Existing exercise screenshot, if useful: `images/lab7.png`

---

## Lab 8: Compromising Integrity with Query Chaining (Step 12)

### Root cause

The application or database allows more than one SQL statement to be processed from a single input. This technique is called stacked queries or query chaining. A semicolon (`;`) can separate one SQL statement from another.

### Payload used

**Employee Name:**

```text
Smith
```

**Authentication TAN:**

```sql
3SL99A'; UPDATE employees SET salary = 900000 WHERE last_name = 'Smith'; --
```

### Why the payload works

1. `3SL99A'` closes the original text value.
2. `;` ends the original SQL statement.
3. `UPDATE employees SET salary = 900000 WHERE last_name = 'Smith'` is an additional statement that changes the salary for matching employees.
4. `--` comments out the remaining part of the original query.
5. If the application and database allow stacked statements, the additional `UPDATE` may run and change the records.

### Unsuccessful attempt and why it did not work

The original lab notes identify leaving out the `--` comment marker as an unsuccessful attempt. Without the comment marker, the rest of the original query may remain after the injected statement. This can leave extra quotation marks or SQL text and cause a syntax error.

### Impact

This weakness affects data integrity. An attacker may change important records, such as employee salaries, product prices, account details, or other business data.

### Prevention

Use prepared statements and give the application database account only the permissions it needs. Disable multiple-statement execution when the application does not require it.

### Evidence – Burp request and response

Add the request showing the modified TAN parameter and the response or lesson result that demonstrates the change. Highlight the semicolon, injected `UPDATE`, comment marker, and the result.

- `images/lab08-request.png`
- `images/lab08-response.png`
- Existing exercise screenshot, if useful: `images/lab8.png`

---

## Lab 9: Compromising Availability with `DROP TABLE` (Step 13)

### Root cause

The server inserts user input directly into an SQL query, and the database account has permission to execute `DROP TABLE`. This may allow an attacker to add a statement that removes a database table.

### Payload used

```sql
'; DROP TABLE access_log; --
```

### Why the payload works

1. `'` closes the original text value.
2. `;` ends the first SQL statement.
3. `DROP TABLE access_log` asks the database to remove the `access_log` table, including its structure and data.
4. `--` comments out the remaining part of the original query.
5. If the database account has the required permission and stacked statements are accepted, the table can be removed.

`DROP TABLE` is different from `DELETE`. `DROP TABLE` removes the table itself, while `DELETE` removes rows but leaves the table structure.

### Unsuccessful attempt and why it did not work

The original lab notes identify `DELETE FROM access_log;` as an unsuccessful attempt for this exercise. It deletes rows from the table but does not remove the table structure. The exercise specifically demonstrates removing the table with `DROP TABLE`.

### Impact

This weakness can affect availability and integrity. Removing an important table may break application features, cause data loss, and remove logs that could be needed during a security investigation.

### Prevention

Use parameterized queries and do not give the normal application database account `DROP` permission. Keep regular backups and monitor database activity.

### Evidence – Burp request and response

Add the request containing the injected statement and the response or lesson result showing the effect. Highlight `DROP TABLE access_log` and the relevant response.

- `images/lab09-request.png`
- `images/lab09-response.png`
- Existing exercise screenshot, if useful: `images/lab9.png`

---

# Part 2: Challenge – Without Password

## Lab 10: Authentication Bypass

### Root cause

The login function builds an SQL query by joining the username and password values directly into the query. It does not safely separate user input from SQL code. As a result, an attacker may change the login condition and bypass the password check.

### Payload used

**Username:**

```sql
admin' OR '1'='1' --
```

**Password:**

```text
anything
```

Example of the resulting query structure:

```sql
SELECT *
FROM users
WHERE username = 'admin' OR '1'='1' --'
AND password = 'anything';
```

### Why the payload works

1. `admin'` closes the original username string.
2. `OR '1'='1'` adds a condition that is always true.
3. `--` comments out the rest of the SQL statement.
4. The password condition after the comment is ignored by the database.
5. The login query may therefore return a result without checking the supplied password as intended.

### Unsuccessful attempt and why it did not work

The original lab notes identify entering only `admin'` without `--` as an unsuccessful attempt. Without the comment marker, the password condition remains in the query. The database may still check the password, so the login bypass does not work as intended.

### Impact

This weakness affects authentication and access control. An attacker may log in without the correct password and access another user's account. If the affected account has administrator privileges, the impact can be especially serious.

### Prevention

Use parameterized queries for username and password fields. Store passwords using a secure password-hashing method and perform authentication and authorization checks on the server.

### Evidence – Burp request and response

Add the captured login request and the corresponding response that demonstrates the successful challenge. Highlight the username payload in the request and the successful login result in the response.

- `images/lab10-request.png`
- `images/lab10-response.png`
- Existing exercise screenshot, if useful: `images/lab10.png`

---

## 5. Results and Findings

I successfully completed all 10 exercises, including the “Without Password” challenge. **There were no failed labs.**

The exercises helped me understand that:

1. `SELECT` retrieves information from a database.
2. `UPDATE` changes existing records.
3. `ALTER TABLE` changes a table's structure.
4. `GRANT` changes database permissions.
5. String and numeric input can both be vulnerable to SQL Injection.
6. Boolean conditions can change the results of a query.
7. Query chaining can allow an additional SQL statement to run.
8. SQL Injection can expose information, change records, remove tables, and bypass authentication.
9. I used Burp Suite for Labs 6–10 to inspect and modify HTTP requests. Labs 1–5 were completed directly in the WebGoat lesson interface.

## 6. Security Impact – CIA Triad

| Security principle | Related exercise | Possible impact |
|---|---|---|
| Confidentiality | Labs 5, 6, and 7 | Unauthorized access to private or sensitive information |
| Integrity | Labs 2 and 8 | Unauthorized changes to database records |
| Availability | Lab 9 | Removal of a database table and interruption of application features |
| Authentication and access control | Lab 10 | Login bypass and unauthorized account access |

## 7. General Prevention

- **Prepared statements / parameterized queries:** Keep SQL commands separate from user input.
- **Server-side validation:** Check the expected type, length, and format of input.
- **Least privilege:** Give application database accounts only the permissions they need.
- **Secure authentication:** Use secure password hashing and perform authentication checks on the server.
- **Safe error handling:** Do not show detailed database errors to normal users.
- **Logging and monitoring:** Record and review unusual database activity.
- **Regular security testing:** Test applications and fix weaknesses before deployment.

## 8. Conclusion

This WebGoat lab helped me understand how SQL Injection works and how it can affect a web application. I practised SQL commands, String SQL Injection, Numeric SQL Injection, Boolean conditions, query chaining, table removal, and authentication bypass.

I completed Labs 1–5 directly in WebGoat without Burp Suite, and used Burp Suite for Labs 6–10 to inspect and modify the requests. Most importantly, I learned that prepared statements, server-side input validation, least-privilege database permissions, and secure authentication are important ways to prevent SQL Injection.

**All 10 exercises and the challenge were completed successfully in the WebGoat training environment. No lab was failed.**

## 9. References

1. OWASP, [SQL Injection](https://owasp.org/www-community/attacks/SQL_Injection).
2. OWASP, [SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html).
3. OWASP, [WebGoat Project](https://owasp.org/www-project-webgoat/).
4. PortSwigger, [Burp Suite Documentation](https://portswigger.net/burp/documentation).

---

# Submission checklist

Before submitting this report:

- [ ] Replace `[Your name]` with your name.
- [ ] For Labs 1–5, add screenshots from the WebGoat lesson interface showing the input and successful result.
- [ ] For Labs 6–10, add the actual Burp Suite request and response screenshots.
- [ ] Highlight the important payload or parameter in each screenshot.
- [ ] Make sure every image path in this Markdown file matches the actual filename and folder.
- [ ] Remove any unsuccessful-attempt example that you did not personally try.
- [ ] Push `write-up.md` and the `images/` folder to your GitHub repository.

## Suggested GitHub folder structure

```text
SQL-Injection-WebGoat/
├── write-up.md
└── images/
    ├── lab01-request.png
    ├── lab01-response.png
    ├── lab02-request.png
    ├── lab02-response.png
    ├── lab03-request.png
    ├── lab03-response.png
    ├── lab04-request.png
    ├── lab04-response.png
    ├── lab05-request.png
    ├── lab05-response.png
    ├── lab06-request.png
    ├── lab06-response.png
    ├── lab07-request.png
    ├── lab07-response.png
    ├── lab08-request.png
    ├── lab08-response.png
    ├── lab09-request.png
    ├── lab09-response.png
    ├── lab10-request.png
    └── lab10-response.png
```

## Git commands

Run these commands in the project folder. Replace `YOUR_GITHUB_REPOSITORY_URL` with your own GitHub repository URL.

```bash
git init
git add write-up.md images/
git commit -m "Add WebGoat SQL Injection write-up"
git branch -M main
git remote add origin YOUR_GITHUB_REPOSITORY_URL
git push -u origin main
```

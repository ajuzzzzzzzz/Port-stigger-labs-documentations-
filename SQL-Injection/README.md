# SQL Injection – Retrieval of Hidden Data

## 1. Assessment Information

| Field                  | Details                              |
| ---------------------- | ------------------------------------ |
| **Assessment Type**    | Web Application Security Testing     |
| **Target**             | PortSwigger Web Security Academy Lab |
| **Application**        | E-commerce Web Application           |
| **Vulnerability**      | SQL Injection                        |
| **Injection Location** | `category` parameter                 |
| **Vulnerability Type** | SQL Injection in `WHERE` clause      |
| **Severity**           | High                                 |
| **Testing Tool**       | Burp Suite                           |
| **Testing Status**     | Confirmed                            |
| **Environment**        | Authorized laboratory environment    |

---

# 2. Executive Summary

During the security assessment, a **SQL Injection vulnerability** was identified in the product category filtering functionality.

The application accepts user-controlled input through the `category` parameter and incorporates this input into a SQL query.

The input was found to be insufficiently protected against SQL syntax manipulation. By injecting a Boolean condition into the parameter, it was possible to modify the logic of the application's SQL `WHERE` clause.

This allowed the tester to bypass the application's restriction on unreleased products and retrieve data that was not intended to be displayed.

The vulnerability demonstrates inadequate separation between user input and SQL query logic.

---

# 3. Scope

The assessment was limited to the authorized PortSwigger Web Security Academy laboratory environment.

### In Scope

* Product category filtering functionality
* `category` HTTP parameter
* SQL query manipulation
* Retrieval of hidden product records

### Out of Scope

* Other PortSwigger laboratories
* External systems
* Real-world applications
* Infrastructure outside the assigned laboratory

---

# 4. Vulnerability Description

SQL Injection occurs when an application uses untrusted user input in a SQL query without properly separating the input from the SQL command structure.

In this lab, the application provides a category filtering function.

A normal request resembles:

```http
GET /filter?category=Gifts HTTP/1.1
```

The application can conceptually construct a query similar to:

```sql
SELECT * FROM products
WHERE category = 'Gifts'
AND released = 1;
```

The `released = 1` condition restricts the results to products that have been released.

Because the `category` value is incorporated into the SQL statement without adequate protection, the SQL query can be manipulated through the parameter.

---

# 5. Attack Surface Analysis

The application was reviewed for user-controlled input.

The following parameter was identified as potentially interesting:

| Parameter  | Location            | Function          | Tested |
| ---------- | ------------------- | ----------------- | ------ |
| `category` | URL query parameter | Product filtering | Yes    |

### Example

```http
GET /filter?category=Gifts HTTP/1.1
```

The `category` parameter was selected for further testing because its value directly influences the products returned by the application.

---

# 6. Testing Methodology

The following methodology was used:

```text
Reconnaissance
      ↓
Identify User Input
      ↓
Intercept HTTP Request
      ↓
Send Request to Burp Repeater
      ↓
Test SQL Syntax
      ↓
Analyze Application Response
      ↓
Modify SQL Logic
      ↓
Verify Unauthorized Data Retrieval
      ↓
Document Finding
```

### Tools Used

* Burp Suite
* Web Browser
* PortSwigger Web Security Academy

---

# 7. Initial Request

A normal request was intercepted using Burp Suite.

```http
GET /filter?category=Gifts HTTP/1.1
Host: <LAB-ID>.web-security-academy.net
```

The application returned products associated with the selected category.

The normal application behavior indicated that additional filtering logic was being applied to the database query.

---

# 8. Vulnerability Identification

The `category` parameter was tested for SQL injection.

The following payload was used:

```text
'+OR+1=1--
```

The modified request conceptually became:

```http
GET /filter?category='+OR+1=1-- HTTP/1.1
Host: <LAB-ID>.web-security-academy.net
```

The request was sent through **Burp Suite Repeater** to observe the application's response.

---

# 9. Payload Analysis

The payload can be broken down into several components:

```text
'
OR
1=1
--
```

### Single Quote `'`

Attempts to terminate the existing SQL string.

### `OR`

Introduces an additional Boolean expression into the SQL condition.

### `1=1`

Creates a condition that evaluates to true.

### `--`

Comments out the remainder of the SQL statement in the relevant SQL syntax context.

---

# 10. Query Manipulation

The application's original query can be represented conceptually as:

```sql
SELECT * FROM products
WHERE category = 'Gifts'
AND released = 1;
```

After injection, the query can conceptually become:

```sql
SELECT * FROM products
WHERE category = ''
OR 1=1
--'
AND released = 1;
```

The expression:

```sql
1=1
```

always evaluates to true.

As a result, the original filtering logic is altered and the `released = 1` restriction can effectively be bypassed.

---

# 11. Exploitation

After sending the modified request, the application returned additional products that were not displayed during normal browsing.

This demonstrated that the SQL injection could be used to manipulate the application's database query and retrieve hidden records.

### Exploitation Result

**SQL Injection: Confirmed**

**Unauthorized data retrieval: Confirmed**

**Hidden product filtering bypass: Confirmed**

---

# 12. Evidence

## Evidence 1 – Normal Request

Capture the original request in Burp Suite.

```text
GET /filter?category=Gifts
```

Screenshot:

```markdown
![Normal Request](screenshots/01-normal-request.png)
```

---

## Evidence 2 – Modified Request

Capture the manipulated request in Burp Repeater.

```text
GET /filter?category='+OR+1=1--
```

Screenshot:

```markdown
![SQL Injection Payload](screenshots/02-sqli-payload.png)
```

---

## Evidence 3 – Successful Exploitation

Capture the application response showing the previously hidden products.

```markdown
![Hidden Products Retrieved](screenshots/03-hidden-products.png)
```

---

# 13. Impact Assessment

The successful exploitation demonstrates that an attacker can manipulate the application's SQL query through a user-controlled parameter.

### Demonstrated Impact

* Bypass of application-level filtering
* Retrieval of hidden product records
* Unauthorized access to database information

### Potential Impact in a Real Application

Depending on database permissions and application architecture, SQL Injection may potentially allow an attacker to:

* Read sensitive database information
* Access user information
* Bypass authentication
* Modify database records
* Delete database records
* Extract credentials or other sensitive data
* Perform further attacks against the application

The actual impact must be determined based on the privileges available to the application's database account.

---

# 14. Severity Assessment

## Severity: High

The vulnerability is classified as **High** for this assessment because the application allows an unauthenticated user-controlled parameter to alter SQL query logic and retrieve information that should not be exposed.

### Severity Factors

| Factor                  | Assessment      |
| ----------------------- | --------------- |
| Attack Complexity       | Low             |
| Authentication Required | None in the lab |
| User Interaction        | None            |
| Confidentiality Impact  | High            |
| Integrity Impact        | Potential       |
| Availability Impact     | Potential       |
| Exploitability          | High            |

> Severity in a production environment should ultimately be determined using the application's actual data sensitivity, database privileges, and business impact.

---

# 15. Root Cause

The primary root cause is the use of user-controlled input within a dynamically constructed SQL query.

Conceptually, vulnerable code may resemble:

```text
query = "SELECT * FROM products WHERE category = '" + user_input + "'"
```

This approach allows user input to become part of the SQL command itself.

The application therefore fails to maintain a clear separation between:

```text
SQL Code
```

and

```text
User Data
```

---

# 16. Remediation

## Primary Recommendation – Parameterized Queries

The application should use **prepared statements / parameterized queries**.

Instead of dynamically concatenating user input:

```text
SELECT * FROM products WHERE category = '<user_input>'
```

the application should use a parameterized query:

```text
SELECT * FROM products WHERE category = ?
```

The category value should then be supplied separately as a parameter.

This prevents the input from being interpreted as SQL syntax.

---

## Additional Recommendations

### 1. Use Parameterized Queries

All database queries involving user-controlled input should use prepared statements.

### 2. Apply Least Privilege

The application's database account should have only the permissions required for normal application functionality.

### 3. Implement Server-Side Validation

Validate parameters according to expected application behavior.

### 4. Avoid Dynamic SQL

Avoid constructing SQL queries through string concatenation wherever possible.

### 5. Implement Secure Error Handling

Database errors should not expose SQL statements, database structures, or sensitive implementation details to users.

### 6. Security Testing

Applications should be regularly tested for SQL Injection using:

* Manual penetration testing
* SAST
* DAST
* Dependency/security scanning
* Code review

---

# 17. Remediation Priority

**Priority: High**

The affected functionality should be remediated before deployment to a production environment.

After remediation, the application should be retested using the original attack payload and additional SQL Injection test cases.

---

# 18. Retest Procedure

After implementing the fix, the following should be performed:

1. Submit a normal category value.
2. Submit SQL metacharacters.
3. Submit Boolean SQL expressions.
4. Submit comment characters.
5. Compare application responses.
6. Verify that SQL syntax is no longer interpreted.
7. Confirm that hidden products remain inaccessible.
8. Review application/database logs for unexpected SQL activity.

### Expected Secure Behavior

The application should treat the injected payload as **data**, not executable SQL syntax.

---

# 19. Finding Summary

| Attribute         | Result                 |
| ----------------- | ---------------------- |
| Vulnerability     | SQL Injection          |
| Location          | `category` parameter   |
| Injection Context | SQL `WHERE` clause     |
| Authentication    | Not required           |
| Exploitation      | Successful             |
| Data Exposure     | Hidden product records |
| Severity          | High                   |
| Remediation       | Parameterized queries  |
| Retest Required   | Yes                    |

---

# 20. Lessons Learned

This lab demonstrates several important web penetration-testing concepts.

### Technical Lessons

* User-controlled parameters can become SQL injection points.
* SQL Injection can occur inside `WHERE` clauses.
* Boolean expressions can manipulate SQL query logic.
* SQL comments can affect query execution.
* Burp Repeater is useful for controlled parameter testing.
* Response changes can provide evidence of successful exploitation.
* Parameterized queries are the primary defense against SQL Injection.

### Penetration Testing Lessons

The important lesson is not simply the payload.

The testing process was:

```text
Identify Input
     ↓
Understand Application Behavior
     ↓
Intercept Request
     ↓
Form Hypothesis
     ↓
Test Input
     ↓
Analyze Response
     ↓
Confirm Vulnerability
     ↓
Demonstrate Impact
     ↓
Recommend Remediation
```

This methodology can be applied to real authorized web application security assessments.

---

# 21. References

* [PortSwigger Web Security Academy – SQL Injection](https://portswigger.net/web-security/sql-injection)
* [PortSwigger – SQL Injection: Retrieve Hidden Data](https://portswigger.net/web-security/sql-injection/lab-retrieve-hidden-data)

---

# 22. Disclaimer

This assessment was performed against an intentionally vulnerable PortSwigger Web Security Academy laboratory environment for educational and authorized security-testing purposes.

No unauthorized systems or third-party applications were targeted.

The techniques documented in this report should only be used against systems for which explicit authorization has been obtained.


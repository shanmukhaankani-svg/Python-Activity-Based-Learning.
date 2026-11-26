# Python Activity-Based Learning

### Python Programming - Practical / Laboratory Record

| | |
|---|---|
| **Student Name** | Ankani Shanmukha Narasimha Swami |
| **Roll Number** | 26000427 |
| **Year/Semester** | 1 |
| **Subject** | Python |
| **Branch** | CSE |

This repository contains **10 selected case studies** from the *Python Activity-Based Learning* list (case studies No. 29, 39, 49, 13, 27, 51, 12, 53, 42, 35). Every case study is documented with its problem statement, objective, assumptions, flowchart, algorithm, pseudocode, Python source code, test cases, output screenshots and conclusion. All programs use only the prescribed syllabus: variables, data types, operators, conditional statements, loops, strings, pattern generation, lists, nested lists, tuples and tuple unpacking.

A printable version of this record is available as [`Python_Activity_Based_Learning_Record.pdf`](Python_Activity_Based_Learning_Record.pdf).

## Table of Contents

| No. | Problem | Case Study | Program |
|-----|---------|------------|---------|
| 1 | [Problem 1: Password Policy Validation Engine](#problem-1-password-policy-validation-engine) | No. 29 | [`problem_01_password_policy_validation.py`](programs/problem_01_password_policy_validation.py) |
| 2 | [Problem 2: Multi-Stage Examination Eligibility System](#problem-2-multi-stage-examination-eligibility-system) | No. 39 | [`problem_02_exam_eligibility_system.py`](programs/problem_02_exam_eligibility_system.py) |
| 3 | [Problem 3: Tuple-Based Product Catalogue Audit](#problem-3-tuple-based-product-catalogue-audit) | No. 49 | [`problem_03_product_catalogue_audit.py`](programs/problem_03_product_catalogue_audit.py) |
| 4 | [Problem 4: ATM Transaction Sequence Simulation](#problem-4-atm-transaction-sequence-simulation) | No. 13 | [`problem_04_atm_transaction_simulation.py`](programs/problem_04_atm_transaction_simulation.py) |
| 5 | [Problem 5: Advanced Numeric Hollow Diamond Pattern Generator](#problem-5-advanced-numeric-hollow-diamond-pattern-generator) | No. 27 | [`problem_05_numeric_hollow_diamond.py`](programs/problem_05_numeric_hollow_diamond.py) |
| 6 | [Problem 6: Bus Passenger Occupancy Simulation](#problem-6-bus-passenger-occupancy-simulation) | No. 51 | [`problem_06_bus_passenger_occupancy.py`](programs/problem_06_bus_passenger_occupancy.py) |
| 7 | [Problem 7: Attendance Recovery Computation](#problem-7-attendance-recovery-computation) | No. 12 | [`problem_07_attendance_recovery.py`](programs/problem_07_attendance_recovery.py) |
| 8 | [Problem 8: Food Waste Monitoring System](#problem-8-food-waste-monitoring-system) | No. 53 | [`problem_08_food_waste_monitoring.py`](programs/problem_08_food_waste_monitoring.py) |
| 9 | [Problem 9: Student Marks Matrix Analysis](#problem-9-student-marks-matrix-analysis) | No. 42 | [`problem_09_student_marks_matrix.py`](programs/problem_09_student_marks_matrix.py) |
| 10 | [Problem 10: Text Compression Using Character Runs](#problem-10-text-compression-using-character-runs) | No. 35 | [`problem_10_text_compression_runs.py`](programs/problem_10_text_compression_runs.py) |

## Repository Structure

```text
Python-Activity-Based-Learning/
|-- README.md
|-- Python_Activity_Based_Learning_Record.pdf
|-- programs/        # the 10 Python programs (problem_01_... to problem_10_...)
`-- assets/
    |-- flowcharts/  # flowchart images used in this README
    `-- screenshots/ # terminal output screenshots
```

## How to Run

Python 3.8 or later is required (no external libraries are used). Run any program from the repository folder:

```bash
python3 programs/problem_01_password_policy_validation.py
```

Each program prompts for its input on the terminal. The inputs used for testing are listed in the *Test Cases* table of every problem.

---

## Problem 1: Password Policy Validation Engine

*Case Study No. 29 - Concepts: Strings, nested loops, lists, tuples, tuple unpacking, conditional statements*

### 1. Problem Statement

Write a Python program that acts as a password policy validation engine for a college portal. The program first reads the number of passwords to be checked and then reads each password as a string. Every password must be evaluated against the following rules: (1) the length must be at least 8 characters; (2) it must contain at least one uppercase letter, one lowercase letter, one digit and one special character from the set ! @ # $ % ^ & *; (3) no character may be repeated three or more times consecutively; and (4) it must not contain any of the prohibited substrings "password", "1234", "qwerty" or "admin" (the check is case-insensitive). For every password the program must display VALID if all rules are satisfied; otherwise it must display INVALID together with the number of failed rules and an explanation of each failed condition.

### 2. Objective

- To apply string indexing, slicing, the **in** membership operator and case conversion for text validation.
- To use nested loops and flag variables to test whether a character category is present in a string.
- To store (label, character-group) pairs in a list of tuples and traverse them using tuple unpacking.
- To build a list of failure messages dynamically and report each failed condition clearly.

### 3. Assumptions

- The user enters a positive whole number for the count of passwords.
- Each password is entered on a single line and may contain any printable characters.
- Special characters accepted by the policy are limited to the set ! @ # $ % ^ & * .
- Prohibited substrings are compared after converting the password to lowercase.
- The program assumes that the user enters valid input according to the problem statement.

### 4. Flowchart

![Flowchart - Problem 1](assets/flowcharts/p01_flow1.png)

*Figure: Flowchart - Problem 1*

### 5. Algorithm

1. Start.
2. Define MIN_LENGTH = 8, the list CATEGORIES of (label, character group) tuples and the list PROHIBITED of forbidden words.
3. Read **count**, the number of passwords to validate, and set **number** = 1.
4. While **number** ≤ **count**, repeat steps 5 to 13.
5. Read **password** and create an empty list **failures**.
6. If the length of the password is less than MIN_LENGTH, append the length failure message.
7. For each (label, group) in CATEGORIES: set **found** = False; scan every character of the password and set **found** = True if the character belongs to the group; if **found** is still False, append "Missing label" to failures.
8. Set **repeated** = False. For i = 0 to length − 3, if password[i], password[i+1] and password[i+2] are equal, set **repeated** = True.
9. If **repeated** is True, append the repetition failure message.
10. Convert the password to lowercase and store it in **lowered**.
11. For each word in PROHIBITED, if the word occurs in **lowered**, append a prohibited-text failure message.
12. If **failures** is empty, display VALID; otherwise display INVALID with the number of failures and each failure message.
13. Increase **number** by 1 and return to step 4.
14. Stop.

### 6. Pseudocode

```text
BEGIN
    SET MIN_LENGTH = 8
    SET CATEGORIES = list of (label, group) pairs:
        uppercase letters, lowercase letters, digits, special characters
    SET PROHIBITED = ["password", "1234", "qwerty", "admin"]
    READ count
    FOR number = 1 TO count DO
        READ password
        SET failures = empty list
        IF LENGTH(password) < MIN_LENGTH THEN
            ADD length message TO failures
        END IF
        FOR EACH (label, group) IN CATEGORIES DO
            SET found = FALSE
            FOR EACH character IN password DO
                IF character IS IN group THEN
                    SET found = TRUE
                END IF
            END FOR
            IF found = FALSE THEN
                ADD "Missing " + label TO failures
            END IF
        END FOR
        SET repeated = FALSE
        FOR i = 0 TO LENGTH(password) - 3 DO
            IF password[i] = password[i+1] = password[i+2] THEN
                SET repeated = TRUE
            END IF
        END FOR
        IF repeated THEN
            ADD repetition message TO failures
        END IF
        SET lowered = LOWERCASE(password)
        FOR EACH word IN PROHIBITED DO
            IF word OCCURS IN lowered THEN
                ADD prohibited-text message TO failures
            END IF
        END FOR
        IF failures IS EMPTY THEN
            DISPLAY "VALID password"
        ELSE
            DISPLAY "INVALID", number of failures
            FOR EACH reason IN failures DO
                DISPLAY reason
            END FOR
        END IF
    END FOR
END
```

### 7. Working Python Code

File: [`programs/problem_01_password_policy_validation.py`](programs/problem_01_password_policy_validation.py)

```python
# Problem 1: Password Policy Validation Engine
MIN_LENGTH = 8
CATEGORIES = [
    ("an uppercase letter", "ABCDEFGHIJKLMNOPQRSTUVWXYZ"),
    ("a lowercase letter", "abcdefghijklmnopqrstuvwxyz"),
    ("a digit", "0123456789"),
    ("a special character (!@#$%^&*)", "!@#$%^&*"),
]
PROHIBITED = ["password", "1234", "qwerty", "admin"]

print("=== Password Policy Validation Engine ===")
count = int(input("Number of passwords to validate: "))

for number in range(1, count + 1):
    password = input(f"Enter password {number}: ")
    failures = []

    # Rule 1: minimum length
    if len(password) < MIN_LENGTH:
        failures.append(f"Length {len(password)} is less than {MIN_LENGTH}")

    # Rule 2: required character categories (tuple unpacking in the loop)
    for label, group in CATEGORIES:
        found = False
        for ch in password:
            if ch in group:
                found = True
        if not found:
            failures.append("Missing " + label)

    # Rule 3: no character repeated three times consecutively
    repeated = False
    for i in range(len(password) - 2):
        if password[i] == password[i + 1] and password[i + 1] == password[i + 2]:
            repeated = True
    if repeated:
        failures.append("Same character repeated 3 or more times in a row")

    # Rule 4: prohibited substrings (case-insensitive)
    lowered = password.lower()
    for word in PROHIBITED:
        if word in lowered:
            failures.append("Contains prohibited text '" + word + "'")

    # Result
    if len(failures) == 0:
        print("  Result: VALID password")
    else:
        print(f"  Result: INVALID ({len(failures)} rule(s) failed)")
        for reason in failures:
            print("   - " + reason)
```

### 8. Test Cases

| Test Case | Input | Expected Output | Actual Output | Status |
|-----------|-------|-----------------|---------------|--------|
| 1 | Strong password: Secure@123<br><code>Input: 1, Secure@123</code> | <code>Result: VALID password</code> | <code>Result: VALID password</code> | PASS |
| 2 | Two failures: Pass1234<br><code>Input: 1, Pass1234</code> | <code>Result: INVALID (2 rule(s) failed)</code><br><code>- Missing a special character (!@#$%^&amp;*)</code><br><code>- Contains prohibited text '1234'</code> | <code>Result: INVALID (2 rule(s) failed)</code><br><code>- Missing a special character (!@#$%^&amp;*)</code><br><code>- Contains prohibited text '1234'</code> | PASS |
| 3 | Very short password: abc<br><code>Input: 1, abc</code> | <code>Result: INVALID (4 rule(s) failed)</code><br><code>- Length 3 is less than 8</code><br><code>- Missing an uppercase letter</code><br><code>- Missing a digit</code> | <code>Result: INVALID (4 rule(s) failed)</code><br><code>- Length 3 is less than 8</code><br><code>- Missing an uppercase letter</code><br><code>- Missing a digit</code> | PASS |
| 4 | Repetition: Hello@@@99<br><code>Input: 1, Hello@@@99</code> | <code>Result: INVALID (1 rule(s) failed)</code><br><code>- Same character repeated 3 or more times in a row</code> | <code>Result: INVALID (1 rule(s) failed)</code><br><code>- Same character repeated 3 or more times in a row</code> | PASS |
| 5 | Boundary length 7: Ab1!abc<br><code>Input: 1, Ab1!abc</code> | <code>Result: INVALID (1 rule(s) failed)</code><br><code>- Length 7 is less than 8</code> | <code>Result: INVALID (1 rule(s) failed)</code><br><code>- Length 7 is less than 8</code> | PASS |
| 6 | Case-insensitive prohibited word: MyADMIN#9x<br><code>Input: 1, MyADMIN#9x</code> | <code>Result: INVALID (1 rule(s) failed)</code><br><code>- Contains prohibited text 'admin'</code> | <code>Result: INVALID (1 rule(s) failed)</code><br><code>- Contains prohibited text 'admin'</code> | PASS |

### 9. Output Screenshots

![Output Screenshot - Problem 1 (Test Case 2: Two failures: Pass1234)](assets/screenshots/p01_test2.png)

*Figure: Output Screenshot - Problem 1 (Test Case 2: Two failures: Pass1234)*

![Output Screenshot - Problem 1 (Test Case 3: Very short password: abc)](assets/screenshots/p01_test3.png)

*Figure: Output Screenshot - Problem 1 (Test Case 3: Very short password: abc)*

### 10. Conclusion

A password policy validation engine was implemented using strings, nested loops, lists, tuples and tuple unpacking. The program checks length, character categories, consecutive repetition and prohibited substrings, and explains every failed rule. All test cases, including the boundary length of 8 characters, produced the expected results, so the objective of the problem was achieved.

---

## Problem 2: Multi-Stage Examination Eligibility System

*Case Study No. 39 - Concepts: Conditional statements, relational operators, lists, string methods, loops*

### 1. Problem Statement

Write a Python program to determine whether a student is eligible to appear in the final examination. The program must read the attendance percentage, the number of laboratory experiments completed, the total number of laboratory experiments, the internal assessment marks (out of 50) and the fee-clearance status (yes/no). The student is eligible only if all four conditions are satisfied: attendance of at least 75%, all laboratory experiments completed, internal marks of at least 20 out of 50, and fees cleared. The program must check every stage independently and, if the student is not eligible, report **every** unmet requirement together with the total number of unmet requirements.

### 2. Objective

- To use multiple independent **if** statements so that every failed condition is detected and reported.
- To use relational operators with float and integer data types and formatted output.
- To store messages in a list and display them with an index-based loop.
- To process string input using strip() and lower() before comparison.

### 3. Assumptions

- Attendance is a number between 0 and 100 and internal marks are between 0 and 50.
- The number of laboratory experiments completed does not exceed the total number of experiments.
- The fee status is entered as the word yes or no in any letter case; extra spaces are ignored.
- The program assumes that the user enters valid input according to the problem statement.

### 4. Flowchart

![Flowchart - Problem 2](assets/flowcharts/p02_flow1.png)

*Figure: Flowchart - Problem 2*

### 5. Algorithm

1. Start.
2. Read the attendance percentage, laboratory experiments completed, total experiments, internal marks and fee status.
3. Convert the fee status to lowercase after removing extra spaces and create an empty list **unmet**.
4. If attendance is less than 75, append the attendance message to **unmet**.
5. If laboratory experiments completed are fewer than the total, append the laboratory message.
6. If internal marks are less than 20, append the internal-marks message.
7. If the fee status is not "yes", append the fee message.
8. If **unmet** is empty, display ELIGIBLE and go to step 10.
9. Otherwise display NOT ELIGIBLE with the number of unmet requirements.
10. Set i = 0. While i is less than the length of **unmet**, display (i + 1) followed by unmet[i] and increase i by 1.
11. Stop.

### 6. Pseudocode

```text
BEGIN
    SET MIN_ATTENDANCE = 75
    SET MIN_INTERNAL = 20
    READ attendance, labs_done, labs_total, internal, fee_status
    SET fee_status = LOWERCASE(TRIM(fee_status))
    SET unmet = empty list
    IF attendance < MIN_ATTENDANCE THEN
        ADD attendance message TO unmet
    END IF
    IF labs_done < labs_total THEN
        ADD laboratory message TO unmet
    END IF
    IF internal < MIN_INTERNAL THEN
        ADD internal-marks message TO unmet
    END IF
    IF fee_status NOT EQUAL "yes" THEN
        ADD fee message TO unmet
    END IF
    IF unmet IS EMPTY THEN
        DISPLAY "ELIGIBLE"
    ELSE
        DISPLAY "NOT ELIGIBLE", LENGTH(unmet)
        FOR i = 0 TO LENGTH(unmet) - 1 DO
            DISPLAY i + 1, unmet[i]
        END FOR
    END IF
END
```

### 7. Working Python Code

File: [`programs/problem_02_exam_eligibility_system.py`](programs/problem_02_exam_eligibility_system.py)

```python
# Problem 2: Multi-Stage Examination Eligibility System
MIN_ATTENDANCE = 75.0
MIN_INTERNAL = 20.0          # 40% of 50 marks

print("=== Final Examination Eligibility Check ===")
attendance = float(input("Attendance percentage (0-100): "))
labs_done = int(input("Laboratory experiments completed: "))
labs_total = int(input("Total laboratory experiments: "))
internal = float(input("Internal assessment marks (out of 50): "))
fee_status = input("Fee cleared? (yes/no): ").strip().lower()

unmet = []                   # every unmet requirement is stored here

if attendance < MIN_ATTENDANCE:
    unmet.append(f"Attendance {attendance:.1f}% is below the required {MIN_ATTENDANCE:.0f}%")
if labs_done < labs_total:
    unmet.append(f"Only {labs_done} of {labs_total} laboratory experiments completed")
if internal < MIN_INTERNAL:
    unmet.append(f"Internal marks {internal:.1f} are below the required {MIN_INTERNAL:.0f}")
if fee_status != "yes":
    unmet.append("Examination fee is not cleared")

print("-" * 50)
if len(unmet) == 0:
    print("RESULT: ELIGIBLE to appear in the final examination")
else:
    print(f"RESULT: NOT ELIGIBLE ({len(unmet)} requirement(s) unmet)")
    for i in range(len(unmet)):
        print(f"  {i + 1}. {unmet[i]}")
```

### 8. Test Cases

| Test Case | Input | Expected Output | Actual Output | Status |
|-----------|-------|-----------------|---------------|--------|
| 1 | All requirements met (82.5, 10/10, 35, yes)<br><code>Input: 82.5, 10, 10, 35, yes</code> | <code>RESULT: ELIGIBLE to appear in the final examination</code> | <code>RESULT: ELIGIBLE to appear in the final examination</code> | PASS |
| 2 | All four requirements unmet (70, 8/10, 15, no)<br><code>Input: 70, 8, 10, 15, no</code> | <code>RESULT: NOT ELIGIBLE (4 requirement(s) unmet)</code><br><code>1. Attendance 70.0% is below the required 75%</code><br><code>2. Only 8 of 10 laboratory experiments completed</code><br><code>3. Internal marks 15.0 are below the required 20</code><br><code>4. Examination fee is not cleared</code> | <code>RESULT: NOT ELIGIBLE (4 requirement(s) unmet)</code><br><code>1. Attendance 70.0% is below the required 75%</code><br><code>2. Only 8 of 10 laboratory experiments completed</code><br><code>3. Internal marks 15.0 are below the required 20</code><br><code>4. Examination fee is not cleared</code> | PASS |
| 3 | Boundary values (75, 10/10, 20, " YES ")<br><code>Input: 75, 10, 10, 20,  YES </code> | <code>RESULT: ELIGIBLE to appear in the final examination</code> | <code>RESULT: ELIGIBLE to appear in the final examination</code> | PASS |
| 4 | Attendance just below limit (74.9, 10/10, 25, yes)<br><code>Input: 74.9, 10, 10, 25, yes</code> | <code>RESULT: NOT ELIGIBLE (1 requirement(s) unmet)</code><br><code>1. Attendance 74.9% is below the required 75%</code> | <code>RESULT: NOT ELIGIBLE (1 requirement(s) unmet)</code><br><code>1. Attendance 74.9% is below the required 75%</code> | PASS |
| 5 | One lab pending (90, 9/10, 30, yes)<br><code>Input: 90, 9, 10, 30, yes</code> | <code>RESULT: NOT ELIGIBLE (1 requirement(s) unmet)</code><br><code>1. Only 9 of 10 laboratory experiments completed</code> | <code>RESULT: NOT ELIGIBLE (1 requirement(s) unmet)</code><br><code>1. Only 9 of 10 laboratory experiments completed</code> | PASS |

### 9. Output Screenshots

![Output Screenshot - Problem 2 (Test Case 1: All requirements met (82.5, 10/10, 35, yes))](assets/screenshots/p02_test1.png)

*Figure: Output Screenshot - Problem 2 (Test Case 1: All requirements met (82.5, 10/10, 35, yes))*

![Output Screenshot - Problem 2 (Test Case 2: All four requirements unmet (70, 8/10, 15, no))](assets/screenshots/p02_test2.png)

*Figure: Output Screenshot - Problem 2 (Test Case 2: All four requirements unmet (70, 8/10, 15, no))*

### 10. Conclusion

A multi-stage eligibility system was implemented using independent conditional statements, a list of messages, formatted output and string methods. Unlike an if-elif chain, the program reports all unmet requirements at once. Boundary values (75% attendance and 20 internal marks) were handled correctly, and every test case matched the expected output, so the objective was achieved.

---

## Problem 3: Tuple-Based Product Catalogue Audit

*Case Study No. 49 - Concepts: Tuples, lists, tuple unpacking, nested loops, if-elif-else*

### 1. Problem Statement

Write a Python program to audit a product catalogue. The user enters the number of products and, for each product, the product ID, unit price (in rupees) and stock quantity. Each record must be stored as a tuple (product_id, price, stock) inside a list. A record is invalid if the product ID is empty, the price is zero or negative, the stock is negative, or the product ID duplicates an earlier valid record. For all valid records the program must calculate the inventory value (price × stock), identify products whose stock is below the reorder level of 10 units and compute the quantity required to restore the stock to the target level of 20 units. Finally, the program must display a formatted catalogue table, the number of valid and invalid records, the reason for each invalid record and the total inventory value.

### 2. Objective

- To store structured records as tuples and keep them in a list.
- To apply tuple unpacking to access the fields of each record.
- To use an if-elif-else chain together with a nested loop for duplicate detection.
- To produce neatly aligned tabular output using formatted strings.

### 3. Assumptions

- The number of products is a positive integer.
- Price is entered as a number and stock as a whole number.
- The reorder level is 10 units and the target stock level is 20 units.
- Only the first occurrence of a product ID is accepted; later repeats are treated as duplicates.
- The program assumes that the user enters valid input according to the problem statement.

### 4. Flowchart

The flowchart is split into parts for readability; the grey circles labelled A and B are connectors that join the parts.

![Flowchart - Problem 3 (Part 1 of 2)](assets/flowcharts/p03_flow1.png)

*Figure: Flowchart - Problem 3 (Part 1 of 2)*

![Flowchart - Problem 3 (Part 2 of 2)](assets/flowcharts/p03_flow2.png)

*Figure: Flowchart - Problem 3 (Part 2 of 2)*

### 5. Algorithm

1. Start.
2. Read the number of products and create an empty list **catalogue**.
3. Repeat for each product: read product ID, price and stock; append the tuple (product ID, price, stock) to **catalogue**.
4. Create empty lists **valid_items** and **invalid_items**.
5. For each record in **catalogue**, unpack it into product_id, price and stock and set reason = "".
6. If product_id is empty, set reason to "Missing product ID". Else if price ≤ 0, set "Price must be positive". Else if stock < 0, set "Stock cannot be negative". Otherwise compare product_id with every item in **valid_items** and set "Duplicate product ID" if a match is found.
7. If reason is empty, append the record to **valid_items**; otherwise append (product_id, reason) to **invalid_items**.
8. Set total_value = 0. For each valid record, unpack it, compute value = price × stock and add it to total_value.
9. If stock < 10, set the note to "Order" followed by (20 − stock); otherwise set the note to "-".
10. Display the table row for each valid record.
11. Display the number of valid records, the number of invalid records and the reason for every invalid record.
12. Display the total inventory value.
13. Stop.

### 6. Pseudocode

```text
BEGIN
    SET REORDER_LEVEL = 10
    SET TARGET_STOCK = 20
    READ total_products
    SET catalogue = empty list
    FOR number = 1 TO total_products DO
        READ product_id, price, stock
        ADD TUPLE (product_id, price, stock) TO catalogue
    END FOR
    SET valid_items = empty list
    SET invalid_items = empty list
    FOR EACH record IN catalogue DO
        UNPACK record INTO product_id, price, stock
        SET reason = ""
        IF product_id IS EMPTY THEN
            SET reason = "Missing product ID"
        ELSE IF price <= 0 THEN
            SET reason = "Price must be positive"
        ELSE IF stock < 0 THEN
            SET reason = "Stock cannot be negative"
        ELSE
            FOR EACH item IN valid_items DO
                IF item.product_id = product_id THEN
                    SET reason = "Duplicate product ID"
                END IF
            END FOR
        END IF
        IF reason = "" THEN
            ADD record TO valid_items
        ELSE
            ADD (product_id, reason) TO invalid_items
        END IF
    END FOR
    SET total_value = 0
    FOR EACH (product_id, price, stock) IN valid_items DO
        SET value = price * stock
        SET total_value = total_value + value
        IF stock < REORDER_LEVEL THEN
            SET note = "Order " + (TARGET_STOCK - stock)
        ELSE
            SET note = "-"
        END IF
        DISPLAY product_id, price, stock, value, note
    END FOR
    DISPLAY counts of valid and invalid records
    FOR EACH (product_id, reason) IN invalid_items DO
        DISPLAY product_id, reason
    END FOR
    DISPLAY total_value
END
```

### 7. Working Python Code

File: [`programs/problem_03_product_catalogue_audit.py`](programs/problem_03_product_catalogue_audit.py)

```python
# Problem 3: Tuple-Based Product Catalogue Audit
REORDER_LEVEL = 10
TARGET_STOCK = 20

print("=== Product Catalogue Audit ===")
total_products = int(input("Number of products: "))

catalogue = []                       # list of (product_id, price, stock) tuples
for number in range(1, total_products + 1):
    product_id = input(f"Product {number} - ID: ").strip()
    price = float(input(f"Product {number} - price (Rs): "))
    stock = int(input(f"Product {number} - stock quantity: "))
    catalogue.append((product_id, price, stock))

valid_items = []
invalid_items = []
for record in catalogue:
    product_id, price, stock = record            # tuple unpacking
    reason = ""
    if product_id == "":
        reason = "Missing product ID"
    elif price <= 0:
        reason = "Price must be positive"
    elif stock < 0:
        reason = "Stock cannot be negative"
    else:
        for item in valid_items:
            if item[0] == product_id:
                reason = "Duplicate product ID"
    if reason == "":
        valid_items.append(record)
    else:
        invalid_items.append((product_id, reason))

print()
print(f"{'ID':<8}{'Price':>10}{'Stock':>8}{'Value':>12}  Replenish")
print("-" * 52)
total_value = 0.0
for product_id, price, stock in valid_items:
    value = price * stock
    total_value = total_value + value
    if stock < REORDER_LEVEL:
        note = f"Order {TARGET_STOCK - stock}"
    else:
        note = "-"
    print(f"{product_id:<8}{price:>10.2f}{stock:>8}{value:>12.2f}  {note}")
print("-" * 52)
print(f"Valid records   : {len(valid_items)}")
print(f"Invalid records : {len(invalid_items)}")
for product_id, reason in invalid_items:
    print(f"  Invalid -> ID '{product_id}': {reason}")
print(f"Total inventory value: Rs. {total_value:.2f}")
```

### 8. Test Cases

| Test Case | Input | Expected Output | Actual Output | Status |
|-----------|-------|-----------------|---------------|--------|
| 1 | Three valid products (P101, P102, P103)<br><code>Input: 3, P101, 50, 25, P102, 120.5, 4, P103, 15, 10</code> | <code>P101 50.00 25 1250.00 -</code><br><code>P102 120.50 4 482.00 Order 16</code><br><code>P103 15.00 10 150.00 -</code><br><code>Valid records : 3</code><br><code>Total inventory value: Rs. 1882.00</code> | <code>P101         50.00      25     1250.00  -</code><br><code>P102        120.50       4      482.00  Order 16</code><br><code>P103         15.00      10      150.00  -</code><br><code>Valid records   : 3</code><br><code>Total inventory value: Rs. 1882.00</code> | PASS |
| 2 | Three invalid records (price, stock, empty ID)<br><code>Input: 3, A1, -5, 3, A2, 10, -1, &lt;Enter&gt;, 10, 5</code> | <code>Valid records : 0</code><br><code>Invalid records : 3</code><br><code>Invalid -&gt; ID 'A1': Price must be positive</code><br><code>Invalid -&gt; ID 'A2': Stock cannot be negative</code><br><code>Invalid -&gt; ID '': Missing product ID</code><br><code>Total inventory value: Rs. 0.00</code> | <code>Valid records   : 0</code><br><code>Invalid records : 3</code><br><code>Invalid -&gt; ID 'A1': Price must be positive</code><br><code>Invalid -&gt; ID 'A2': Stock cannot be negative</code><br><code>Invalid -&gt; ID '': Missing product ID</code><br><code>Total inventory value: Rs. 0.00</code> | PASS |
| 3 | Duplicate product ID (X1 entered twice)<br><code>Input: 2, X1, 10, 5, X1, 20, 6</code> | <code>X1 10.00 5 50.00 Order 15</code><br><code>Invalid -&gt; ID 'X1': Duplicate product ID</code><br><code>Total inventory value: Rs. 50.00</code> | <code>X1           10.00       5       50.00  Order 15</code><br><code>Invalid -&gt; ID 'X1': Duplicate product ID</code><br><code>Total inventory value: Rs. 50.00</code> | PASS |
| 4 | Reorder boundary (stock 9 and stock 10)<br><code>Input: 2, B1, 100, 9, B2, 100, 10</code> | <code>B1 100.00 9 900.00 Order 11</code><br><code>B2 100.00 10 1000.00 -</code><br><code>Total inventory value: Rs. 1900.00</code> | <code>B1          100.00       9      900.00  Order 11</code><br><code>B2          100.00      10     1000.00  -</code><br><code>Total inventory value: Rs. 1900.00</code> | PASS |
| 5 | Valid product with zero stock<br><code>Input: 1, Z1, 5, 0</code> | <code>Z1 5.00 0 0.00 Order 20</code><br><code>Valid records : 1</code> | <code>Z1            5.00       0        0.00  Order 20</code><br><code>Valid records   : 1</code> | PASS |

### 9. Output Screenshots

![Output Screenshot - Problem 3 (Test Case 1: Three valid products (P101, P102, P103))](assets/screenshots/p03_test1.png)

*Figure: Output Screenshot - Problem 3 (Test Case 1: Three valid products (P101, P102, P103))*

![Output Screenshot - Problem 3 (Test Case 2: Three invalid records (price, stock, empty ID))](assets/screenshots/p03_test2.png)

*Figure: Output Screenshot - Problem 3 (Test Case 2: Three invalid records (price, stock, empty ID))*

### 10. Conclusion

The product catalogue audit was implemented using a list of tuples, tuple unpacking, conditional statements and nested loops. Invalid and duplicate records were separated from valid ones, inventory values were calculated and replenishment quantities were identified at the 10-unit boundary. All test cases agreed with the expected outputs, so the objective of the problem was achieved.

---

## Problem 4: ATM Transaction Sequence Simulation

*Case Study No. 13 - Concepts: while loop, if-elif ladder, arithmetic operators, lists of tuples*

### 1. Problem Statement

Write a Python program to simulate a sequence of ATM transactions. The user enters the opening balance and then repeatedly enters a transaction type (D for deposit, W for withdrawal, Q to quit) followed by an amount. The program must maintain the balance and enforce the following rules: the amount must be positive; a withdrawal may not exceed Rs. 20000 per transaction, must be a multiple of 100 and may not exceed the available balance; any other transaction type is invalid. Every rejected transaction must be reported with its reason and must not change the balance. When the user enters Q, the program must display a transaction summary listing every transaction with its status, the total deposited, the total withdrawn, the number of successful and rejected transactions and the closing balance.

### 2. Objective

- To use a **while** loop with a sentinel value (Q) for repeated input processing.
- To apply an if-elif ladder to validate transactions and maintain a running balance.
- To record every transaction as a tuple in a list and unpack the tuples while printing the summary.
- To practise arithmetic operators (+, -, %) and comparison operators in a realistic simulation.

### 3. Assumptions

- The opening balance and all amounts are whole numbers of rupees.
- The transaction type is entered as a letter; lowercase letters are accepted and converted to uppercase.
- The amount is entered only when the transaction type is D or W.
- The withdrawal limit is Rs. 20000 per transaction and withdrawals must be multiples of 100.
- The program assumes that the user enters valid input according to the problem statement.

### 4. Flowchart

![Flowchart - Problem 4](assets/flowcharts/p04_flow1.png)

*Figure: Flowchart - Problem 4*

### 5. Algorithm

1. Start.
2. Read the opening balance; set balance = opening balance, total_deposited = 0, total_withdrawn = 0, successful = 0 and create an empty list **history**.
3. Read the transaction type, remove spaces and convert it to uppercase.
4. While the transaction type is not "Q", repeat steps 5 to 11.
5. If the type is neither "D" nor "W", display an error, append a rejected tuple to **history** and go to step 11.
6. Read the amount.
7. If the amount ≤ 0, display an error, append a rejected tuple and go to step 11.
8. If the type is "D", add the amount to balance and total_deposited, increase successful, append a success tuple and go to step 11.
9. For a withdrawal, check the rules in order: if the amount is more than 20000, or is not a multiple of 100, or is more than the balance, display the matching rejection reason, append a rejected tuple to **history** and go to step 11.
10. If no rule is violated, subtract the amount from balance, add it to total_withdrawn, increase successful and append a success tuple.
11. Read the next transaction type (strip, uppercase) and return to step 4.
12. For each tuple in **history**, unpack it into kind, amount and status and display it as a numbered line.
13. Display the opening balance, total deposited, total withdrawn, successful and rejected counts and the closing balance.
14. Stop.

### 6. Pseudocode

```text
BEGIN
    SET MAX_WITHDRAWAL = 20000
    READ opening_balance
    SET balance = opening_balance
    SET total_deposited = 0, total_withdrawn = 0, successful = 0
    SET history = empty list
    READ choice, CONVERT TO UPPERCASE
    WHILE choice NOT EQUAL "Q" DO
        IF choice NOT EQUAL "D" AND choice NOT EQUAL "W" THEN
            DISPLAY "invalid transaction type"
            ADD (choice, 0, "Rejected") TO history
        ELSE
            READ amount
            IF amount <= 0 THEN
                DISPLAY "amount must be positive"
                ADD (choice, amount, "Rejected") TO history
            ELSE IF choice = "D" THEN
                SET balance = balance + amount
                SET total_deposited = total_deposited + amount
                SET successful = successful + 1
                ADD (choice, amount, "Success") TO history
            ELSE IF amount > MAX_WITHDRAWAL THEN
                DISPLAY "exceeds withdrawal limit"
                ADD (choice, amount, "Rejected") TO history
            ELSE IF amount MOD 100 NOT EQUAL 0 THEN
                DISPLAY "must be a multiple of 100"
                ADD (choice, amount, "Rejected") TO history
            ELSE IF amount > balance THEN
                DISPLAY "insufficient balance"
                ADD (choice, amount, "Rejected") TO history
            ELSE
                SET balance = balance - amount
                SET total_withdrawn = total_withdrawn + amount
                SET successful = successful + 1
                ADD (choice, amount, "Success") TO history
            END IF
        END IF
        READ choice, CONVERT TO UPPERCASE
    END WHILE
    FOR i = 0 TO LENGTH(history) - 1 DO
        UNPACK history[i] INTO kind, amount, status
        DISPLAY i + 1, kind, amount, status
    END FOR
    DISPLAY opening_balance, total_deposited, total_withdrawn
    DISPLAY successful, LENGTH(history) - successful
    DISPLAY balance
END
```

### 7. Working Python Code

File: [`programs/problem_04_atm_transaction_simulation.py`](programs/problem_04_atm_transaction_simulation.py)

```python
# Problem 4: ATM Transaction Sequence Simulation
MAX_WITHDRAWAL = 20000

print("=== ATM Transaction Simulation ===")
opening_balance = int(input("Opening balance (Rs): "))
balance = opening_balance
total_deposited = 0
total_withdrawn = 0
successful = 0
history = []                         # list of (type, amount, status) tuples

choice = input("Transaction (D=Deposit, W=Withdraw, Q=Quit): ").strip().upper()
while choice != "Q":
    if choice != "D" and choice != "W":
        print("  Rejected: invalid transaction type")
        history.append((choice, 0, "Rejected - invalid type"))
    else:
        amount = int(input("  Amount (Rs): "))
        if amount <= 0:
            print("  Rejected: amount must be positive")
            history.append((choice, amount, "Rejected - invalid amount"))
        elif choice == "D":
            balance = balance + amount
            total_deposited = total_deposited + amount
            successful = successful + 1
            print(f"  Deposit successful. Balance: Rs. {balance}")
            history.append((choice, amount, "Success"))
        elif amount > MAX_WITHDRAWAL:
            print("  Rejected: exceeds withdrawal limit of Rs. 20000")
            history.append((choice, amount, "Rejected - limit exceeded"))
        elif amount % 100 != 0:
            print("  Rejected: amount must be a multiple of 100")
            history.append((choice, amount, "Rejected - not multiple of 100"))
        elif amount > balance:
            print("  Rejected: insufficient balance")
            history.append((choice, amount, "Rejected - insufficient balance"))
        else:
            balance = balance - amount
            total_withdrawn = total_withdrawn + amount
            successful = successful + 1
            print(f"  Withdrawal successful. Balance: Rs. {balance}")
            history.append((choice, amount, "Success"))
    choice = input("Transaction (D=Deposit, W=Withdraw, Q=Quit): ").strip().upper()

print()
print("----- Transaction Summary -----")
for i in range(len(history)):
    kind, amount, status = history[i]            # tuple unpacking
    print(f"{i + 1}. {kind:<2}{amount:>8}  {status}")
print("-------------------------------")
print(f"Opening balance       : Rs. {opening_balance}")
print(f"Total deposited       : Rs. {total_deposited}")
print(f"Total withdrawn       : Rs. {total_withdrawn}")
print(f"Successful / Rejected : {successful} / {len(history) - successful}")
print(f"Closing balance       : Rs. {balance}")
```

### 8. Test Cases

| Test Case | Input | Expected Output | Actual Output | Status |
|-----------|-------|-----------------|---------------|--------|
| 1 | Mixed sequence: D 2000, W 1500, W 10000, W 250, X<br><code>Input: 5000, D, 2000, W, 1500, W, 10000, W, 250, X, Q</code> | <code>Deposit successful. Balance: Rs. 7000</code><br><code>Withdrawal successful. Balance: Rs. 5500</code><br><code>Rejected: insufficient balance</code><br><code>Rejected: amount must be a multiple of 100</code><br><code>Rejected: invalid transaction type</code><br><code>Successful / Rejected : 2 / 3</code><br><code>Closing balance : Rs. 5500</code> | <code>Deposit successful. Balance: Rs. 7000</code><br><code>Withdrawal successful. Balance: Rs. 5500</code><br><code>Rejected: insufficient balance</code><br><code>Rejected: amount must be a multiple of 100</code><br><code>Rejected: invalid transaction type</code><br><code>Successful / Rejected : 2 / 3</code><br><code>Closing balance       : Rs. 5500</code> | PASS |
| 2 | Withdrawal limit: W 25000 then W 20000<br><code>Input: 50000, W, 25000, W, 20000, Q</code> | <code>Rejected: exceeds withdrawal limit of Rs. 20000</code><br><code>Withdrawal successful. Balance: Rs. 30000</code><br><code>Total withdrawn : Rs. 20000</code><br><code>Closing balance : Rs. 30000</code> | <code>Rejected: exceeds withdrawal limit of Rs. 20000</code><br><code>Withdrawal successful. Balance: Rs. 30000</code><br><code>Total withdrawn       : Rs. 20000</code><br><code>Closing balance       : Rs. 30000</code> | PASS |
| 3 | Boundary: withdraw the full balance, then W 100<br><code>Input: 3000, W, 3000, W, 100, Q</code> | <code>Withdrawal successful. Balance: Rs. 0</code><br><code>Rejected: insufficient balance</code><br><code>Closing balance : Rs. 0</code> | <code>Withdrawal successful. Balance: Rs. 0</code><br><code>Rejected: insufficient balance</code><br><code>Closing balance       : Rs. 0</code> | PASS |
| 4 | Invalid amounts and lowercase type (D 0, W -500, d 500)<br><code>Input: 1000, D, 0, W, -500, d, 500, Q</code> | <code>Rejected: amount must be positive</code><br><code>Deposit successful. Balance: Rs. 1500</code><br><code>Successful / Rejected : 1 / 2</code><br><code>Closing balance : Rs. 1500</code> | <code>Rejected: amount must be positive</code><br><code>Deposit successful. Balance: Rs. 1500</code><br><code>Successful / Rejected : 1 / 2</code><br><code>Closing balance       : Rs. 1500</code> | PASS |

### 9. Output Screenshots

![Output Screenshot - Problem 4 (Test Case 1: Mixed sequence: D 2000, W 1500, W 10000, W 250, X)](assets/screenshots/p04_test1.png)

*Figure: Output Screenshot - Problem 4 (Test Case 1: Mixed sequence: D 2000, W 1500, W 10000, W 250, X)*

![Output Screenshot - Problem 4 (Test Case 2: Withdrawal limit: W 25000 then W 20000)](assets/screenshots/p04_test2.png)

*Figure: Output Screenshot - Problem 4 (Test Case 2: Withdrawal limit: W 25000 then W 20000)*

### 10. Conclusion

The ATM transaction simulation was implemented using a sentinel-controlled while loop, an if-elif validation ladder, a running balance and a list of tuples that was unpacked to print the summary. Deposits, withdrawals, limit checks, multiples of 100 and insufficient-balance cases were all handled, and rejected transactions never altered the balance. All test cases matched the expected output, so the objective was achieved.

---

## Problem 5: Advanced Numeric Hollow Diamond Pattern Generator

*Case Study No. 27 - Concepts: Input validation, for/while loops, pattern generation, string repetition*

### 1. Problem Statement

Write a Python program to generate a hollow numeric diamond pattern. The user enters the number of rows n. The dimension is valid only if n is an odd number between 3 and 21 (inclusive); for any other value the program must display an error message and ask for the dimension again until a valid value is entered. The diamond has n rows. Row k of the upper half displays the digit k (the last digit of k is used when k exceeds 9) at its left and right edges only, with the interior of the row left blank; the lower half is the mirror image of the upper half. The pattern must be carefully aligned so that the left and right edges form a symmetric diamond.

### 2. Objective

- To use nested decision logic and a **while** loop to validate user input repeatedly.
- To use a **for** loop with arithmetic on row numbers to generate a symmetric pattern.
- To build lines using string repetition and concatenation for precise alignment.
- To apply the modulus operator (%) for odd-number checking and digit wrapping.

### 3. Assumptions

- The dimension n is entered as a whole number.
- A valid dimension is an odd integer from 3 to 21, so that the diamond has a single middle row.
- For rows numbered 10 and above, the last digit of the row number is displayed (for example, 10 is shown as 0).
- The program assumes that the user enters valid input according to the problem statement, apart from the dimension range which is validated by the program.

### 4. Flowchart

![Flowchart - Problem 5](assets/flowcharts/p05_flow1.png)

*Figure: Flowchart - Problem 5*

### 5. Algorithm

1. Start.
2. Read the number of rows n.
3. While n < 3 or n > 21 or n is even, display an error message and read n again.
4. Calculate mid = (n + 1) // 2, the number of the middle row, and set row = 1.
5. While row ≤ n, repeat steps 6 to 10.
6. If row ≤ mid, set level = row; otherwise set level = n − row + 1.
7. Set digit = last digit of level, i.e. level % 10, converted to a string.
8. Set line = (mid − level) spaces followed by digit.
9. If level > 1, append (2 × level − 3) spaces and the digit again to line.
10. Display line and increase row by 1.
11. Stop.

### 6. Pseudocode

```text
BEGIN
    READ n
    WHILE n < 3 OR n > 21 OR n MOD 2 = 0 DO
        DISPLAY "Invalid dimension"
        READ n
    END WHILE
    SET mid = (n + 1) DIV 2
    FOR row = 1 TO n DO
        IF row <= mid THEN
            SET level = row
        ELSE
            SET level = n - row + 1
        END IF
        SET digit = TEXT(level MOD 10)
        SET line = SPACES(mid - level) + digit
        IF level > 1 THEN
            SET line = line + SPACES(2 * level - 3) + digit
        END IF
        DISPLAY line
    END FOR
END
```

### 7. Working Python Code

File: [`programs/problem_05_numeric_hollow_diamond.py`](programs/problem_05_numeric_hollow_diamond.py)

```python
# Problem 5: Advanced Numeric Hollow Diamond Pattern Generator
print("=== Hollow Numeric Diamond ===")
n = int(input("Enter the number of rows (odd, 3 to 21): "))

# Validation: keep asking until the dimension is acceptable
while n < 3 or n > 21 or n % 2 == 0:
    print("Invalid dimension! Enter an odd number between 3 and 21.")
    n = int(input("Enter the number of rows (odd, 3 to 21): "))

mid = (n + 1) // 2                   # number of the middle row
print()
for row in range(1, n + 1):
    if row <= mid:
        level = row                  # upper half (including the middle row)
    else:
        level = n - row + 1          # lower half mirrors the upper half
    digit = str(level % 10)          # last digit of the level number
    line = " " * (mid - level) + digit
    if level > 1:
        line = line + " " * (2 * level - 3) + digit
    print(line)
```

### 8. Test Cases

| Test Case | Input | Expected Output | Actual Output | Status |
|-----------|-------|-----------------|---------------|--------|
| 1 | n = 5 (valid)<br><code>Input: 5</code> | <code>&nbsp;&nbsp;1</code><br><code>&nbsp;2&nbsp;2</code><br><code>3&nbsp;&nbsp;&nbsp;3</code><br><code>&nbsp;2&nbsp;2</code><br><code>&nbsp;&nbsp;1</code> | <code>&nbsp;&nbsp;1</code><br><code>&nbsp;2&nbsp;2</code><br><code>3&nbsp;&nbsp;&nbsp;3</code><br><code>&nbsp;2&nbsp;2</code><br><code>&nbsp;&nbsp;1</code> | PASS |
| 2 | n = 7 (valid)<br><code>Input: 7</code> | <code>&nbsp;&nbsp;&nbsp;1</code><br><code>&nbsp;&nbsp;2&nbsp;2</code><br><code>&nbsp;3&nbsp;&nbsp;&nbsp;3</code><br><code>4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4</code><br><code>&nbsp;3&nbsp;&nbsp;&nbsp;3</code><br><code>&nbsp;&nbsp;2&nbsp;2</code><br><code>&nbsp;&nbsp;&nbsp;1</code> | <code>&nbsp;&nbsp;&nbsp;1</code><br><code>&nbsp;&nbsp;2&nbsp;2</code><br><code>&nbsp;3&nbsp;&nbsp;&nbsp;3</code><br><code>4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4</code><br><code>&nbsp;3&nbsp;&nbsp;&nbsp;3</code><br><code>&nbsp;&nbsp;2&nbsp;2</code><br><code>&nbsp;&nbsp;&nbsp;1</code> | PASS |
| 3 | Invalid even value 4, then valid 3<br><code>Input: 4, 3</code> | <code>Invalid&nbsp;dimension!&nbsp;Enter&nbsp;an&nbsp;odd&nbsp;number&nbsp;between&nbsp;3&nbsp;and&nbsp;21.</code><br><code>&nbsp;1</code><br><code>2&nbsp;2</code> | <code>Invalid&nbsp;dimension!&nbsp;Enter&nbsp;an&nbsp;odd&nbsp;number&nbsp;between&nbsp;3&nbsp;and&nbsp;21.</code><br><code>&nbsp;1</code><br><code>2&nbsp;2</code> | PASS |
| 4 | Invalid values 1 and 23 (out of range), then 3<br><code>Input: 1, 23, 3</code> | <code>Invalid&nbsp;dimension!&nbsp;Enter&nbsp;an&nbsp;odd&nbsp;number&nbsp;between&nbsp;3&nbsp;and&nbsp;21.</code><br><code>&nbsp;1</code><br><code>2&nbsp;2</code> | <code>Invalid&nbsp;dimension!&nbsp;Enter&nbsp;an&nbsp;odd&nbsp;number&nbsp;between&nbsp;3&nbsp;and&nbsp;21.</code><br><code>&nbsp;1</code><br><code>2&nbsp;2</code> | PASS |
| 5 | Maximum boundary n = 21 (top and middle rows)<br><code>Input: 21</code> | <code>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1</code><br><code>1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1</code> | <code>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1</code><br><code>1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1</code> | PASS |

### 9. Output Screenshots

![Output Screenshot - Problem 5 (Test Case 1: n = 5 (valid))](assets/screenshots/p05_test1.png)

*Figure: Output Screenshot - Problem 5 (Test Case 1: n = 5 (valid))*

![Output Screenshot - Problem 5 (Test Case 3: Invalid even value 4, then valid 3)](assets/screenshots/p05_test3.png)

*Figure: Output Screenshot - Problem 5 (Test Case 3: Invalid even value 4, then valid 3)*

### 10. Conclusion

A hollow numeric diamond generator was implemented using input validation with a while loop, a for loop, conditional statements, the modulus operator and string repetition for alignment. Invalid dimensions were rejected repeatedly until a valid odd value was entered, and the pattern remained symmetric for all tested sizes including the maximum value 21. All test cases matched the output, so the objective was achieved.

---

## Problem 6: Bus Passenger Occupancy Simulation

*Case Study No. 51 - Concepts: Loops, nested conditions, lists, tuples, tuple unpacking*

### 1. Problem Statement

Write a Python program to simulate the passenger load of a bus along a route. The user enters the bus capacity and the number of stops. For each stop, the program reads the number of passengers alighting and the number of passengers boarding. The number of passengers on board after each stop is calculated as (previous count − alighting + boarding). A stop record is invalid if the number alighting exceeds the passengers currently on board; such a record must be ignored and flagged. If the passengers on board exceed the bus capacity after boarding, the stop must be flagged as a capacity violation together with the number of passengers in excess. After processing all stops, the program must display a table of all stops, the peak occupancy with the stop at which it occurs, the number of capacity violations and the number of passengers remaining at the end of the route.

### 2. Objective

- To simulate a changing quantity (passengers on board) using a loop and running variables.
- To store tuples of stop records in a list and traverse them using tuple unpacking.
- To combine nested conditions to detect invalid records and capacity violations.
- To track maximum values and their positions while iterating.

### 3. Assumptions

- The capacity and the number of stops are positive whole numbers.
- Passenger counts are non-negative whole numbers.
- The bus is empty before the first stop.
- On a capacity violation, the simulation still counts the excess passengers on board and reports the violation.
- The program assumes that the user enters valid input according to the problem statement.

### 4. Flowchart

![Flowchart - Problem 6](assets/flowcharts/p06_flow1.png)

*Figure: Flowchart - Problem 6*

### 5. Algorithm

1. Start.
2. Read the bus capacity and the number of stops.
3. Set on_board = 0, peak = 0, peak_stop = 0, violations = 0 and create an empty list **records**.
4. For stop = 1 to total_stops, repeat steps 5 to 9.
5. Read the number alighting and the number boarding.
6. If alighting is greater than on_board, set status = "INVALID RECORD" and go to step 9 (on_board is not changed).
7. Otherwise set on_board = on_board − alighting + boarding.
8. If on_board is greater than the capacity, set a capacity-violation status with the excess and increase violations; otherwise set status = "OK". If on_board is greater than peak, update peak and peak_stop.
9. Append the tuple (stop, alighting, boarding, on_board, status) to **records**.
10. Display the table header; then for each tuple in **records**, unpack it and display one row.
11. Display the peak occupancy with its stop, the number of capacity violations and the passengers on board at the end.
12. Stop.

### 6. Pseudocode

```text
BEGIN
    READ capacity, total_stops
    SET on_board = 0, peak = 0, peak_stop = 0, violations = 0
    SET records = empty list
    FOR stop = 1 TO total_stops DO
        READ alighting, boarding
        IF alighting > on_board THEN
            SET status = "INVALID RECORD"
        ELSE
            SET on_board = on_board - alighting + boarding
            IF on_board > capacity THEN
                SET status = "CAPACITY VIOLATION (+" + (on_board - capacity) + ")"
                SET violations = violations + 1
            ELSE
                SET status = "OK"
            END IF
            IF on_board > peak THEN
                SET peak = on_board
                SET peak_stop = stop
            END IF
        END IF
        ADD TUPLE (stop, alighting, boarding, on_board, status) TO records
    END FOR
    DISPLAY table header
    FOR EACH (stop, alighting, boarding, count, status) IN records DO
        DISPLAY stop, alighting, boarding, count, status
    END FOR
    DISPLAY peak, peak_stop, violations, on_board
END
```

### 7. Working Python Code

File: [`programs/problem_06_bus_passenger_occupancy.py`](programs/problem_06_bus_passenger_occupancy.py)

```python
# Problem 6: Bus Passenger Occupancy Simulation
print("=== Bus Passenger Occupancy Simulation ===")
capacity = int(input("Bus capacity (passengers): "))
total_stops = int(input("Number of stops: "))

on_board = 0
peak = 0
peak_stop = 0
violations = 0
records = []                  # (stop, alighting, boarding, on_board, status)

for stop in range(1, total_stops + 1):
    alighting = int(input(f"Stop {stop} - passengers alighting: "))
    boarding = int(input(f"Stop {stop} - passengers boarding : "))
    if alighting > on_board:
        status = "INVALID RECORD"
    else:
        on_board = on_board - alighting + boarding
        if on_board > capacity:
            status = f"CAPACITY VIOLATION (+{on_board - capacity})"
            violations = violations + 1
        else:
            status = "OK"
        if on_board > peak:
            peak = on_board
            peak_stop = stop
    records.append((stop, alighting, boarding, on_board, status))

print()
print(f"{'Stop':<6}{'Alight':>8}{'Board':>8}{'OnBoard':>9}  Status")
print("-" * 56)
for stop, alighting, boarding, count, status in records:     # tuple unpacking
    print(f"{stop:<6}{alighting:>8}{boarding:>8}{count:>9}  {status}")
print("-" * 56)
print(f"Peak occupancy      : {peak} passengers at stop {peak_stop}")
print(f"Capacity violations : {violations}")
print(f"Passengers at end   : {on_board}")
```

### 8. Test Cases

| Test Case | Input | Expected Output | Actual Output | Status |
|-----------|-------|-----------------|---------------|--------|
| 1 | Capacity 40, 4 stops: (0,25) (5,20) (10,8) (30,2)<br><code>Input: 40, 4, 0, 25, 5, 20, 10, 8, 30, 2</code> | <code>1 0 25 25 OK</code><br><code>2 5 20 40 OK</code><br><code>3 10 8 38 OK</code><br><code>4 30 2 10 OK</code><br><code>Peak occupancy : 40 passengers at stop 2</code><br><code>Capacity violations : 0</code> | <code>1            0      25       25  OK</code><br><code>2            5      20       40  OK</code><br><code>3           10       8       38  OK</code><br><code>4           30       2       10  OK</code><br><code>Peak occupancy      : 40 passengers at stop 2</code><br><code>Capacity violations : 0</code> | PASS |
| 2 | Capacity 30, overload at stop 2: (0,20) (2,15) (10,5)<br><code>Input: 30, 3, 0, 20, 2, 15, 10, 5</code> | <code>2 2 15 33 CAPACITY VIOLATION (+3)</code><br><code>3 10 5 28 OK</code><br><code>Peak occupancy : 33 passengers at stop 2</code><br><code>Capacity violations : 1</code> | <code>2            2      15       33  CAPACITY VIOLATION (+3)</code><br><code>3           10       5       28  OK</code><br><code>Peak occupancy      : 33 passengers at stop 2</code><br><code>Capacity violations : 1</code> | PASS |
| 3 | Invalid record at stop 2: (0,10) (15,5)<br><code>Input: 30, 2, 0, 10, 15, 5</code> | <code>2 15 5 10 INVALID RECORD</code><br><code>Peak occupancy : 10 passengers at stop 1</code><br><code>Passengers at end : 10</code> | <code>2           15       5       10  INVALID RECORD</code><br><code>Peak occupancy      : 10 passengers at stop 1</code><br><code>Passengers at end   : 10</code> | PASS |
| 4 | Bus empties completely: (0,30) (10,0) (20,0)<br><code>Input: 50, 3, 0, 30, 10, 0, 20, 0</code> | <code>3 20 0 0 OK</code><br><code>Peak occupancy : 30 passengers at stop 1</code><br><code>Passengers at end : 0</code> | <code>3           20       0        0  OK</code><br><code>Peak occupancy      : 30 passengers at stop 1</code><br><code>Passengers at end   : 0</code> | PASS |

### 9. Output Screenshots

![Output Screenshot - Problem 6 (Test Case 1: Capacity 40, 4 stops: (0,25) (5,20) (10,8) (30,2))](assets/screenshots/p06_test1.png)

*Figure: Output Screenshot - Problem 6 (Test Case 1: Capacity 40, 4 stops: (0,25) (5,20) (10,8) (30,2))*

![Output Screenshot - Problem 6 (Test Case 2: Capacity 30, overload at stop 2: (0,20) (2,15) (10,5))](assets/screenshots/p06_test2.png)

*Figure: Output Screenshot - Problem 6 (Test Case 2: Capacity 30, overload at stop 2: (0,20) (2,15) (10,5))*

### 10. Conclusion

The bus occupancy simulation was implemented using a for loop, running variables, nested conditional statements, a list of tuples and tuple unpacking. The program correctly detected invalid records, capacity violations and the exact-capacity boundary case, and it tracked the peak occupancy and its stop. All test cases agreed with the displayed output, so the objective was achieved.

---

## Problem 7: Attendance Recovery Computation

*Case Study No. 12 - Concepts: while loop, tuples, tuple unpacking, integer arithmetic, conditions*

### 1. Problem Statement

Write a Python program to compute how many more classes a student must attend to become eligible. The user enters the number of classes held so far, the number of classes attended so far and the required attendance percentage (a whole number). The program must display the current attendance percentage. If the student is already eligible, it must say that no recovery classes are required. Otherwise, the program must analyse three future-attendance scenarios — attending every class, attending 9 out of every 10 classes, and attending 4 out of every 5 classes — and for each scenario display the minimum number of future classes (counted from now, attending the first classes of each block) needed to reach the threshold together with the final attendance percentage. If a scenario can never raise the attendance to the threshold, the program must report that the threshold cannot be reached.

### 2. Objective

- To model a repeated process with a **while** loop whose condition is tested before every iteration.
- To store scenarios as a list of tuples and unpack each tuple in a for loop.
- To compare percentages using integer arithmetic to avoid rounding errors.
- To recognise situations where a loop would never terminate and guard against them.

### 3. Assumptions

- Classes held is greater than zero and classes attended does not exceed classes held.
- The required percentage is a whole number between 1 and 99.
- In each scenario the student attends the first classes of every block (for example the first 9 of every 10).
- A scenario whose attendance rate is less than or equal to the threshold cannot raise a below-threshold attendance to the threshold.
- The program assumes that the user enters valid input according to the problem statement.

### 4. Flowchart

The flowchart is split into parts for readability; the grey circles labelled A and B are connectors that join the parts.

![Flowchart - Problem 7 (Part 1 of 2)](assets/flowcharts/p07_flow1.png)

*Figure: Flowchart - Problem 7 (Part 1 of 2)*

![Flowchart - Problem 7 (Part 2 of 2)](assets/flowcharts/p07_flow2.png)

*Figure: Flowchart - Problem 7 (Part 2 of 2)*

### 5. Algorithm

1. Start.
2. Read classes held, classes attended and the required percentage (threshold).
3. Calculate current = attended × 100 / held and display it.
4. If attended × 100 ≥ threshold × held, display that the student is already eligible and go to step 11.
5. Otherwise display that attendance is below the requirement.
6. For each scenario tuple (name, attend_part, block) in the scenario list, repeat steps 7 to 10.
7. If attend_part × 100 ≤ threshold × block, display that the threshold cannot be reached and continue with the next scenario.
8. Set present = attended, total = held and extra = 0.
9. While present × 100 < threshold × total: if extra % block < attend_part, increase present by 1; then increase total and extra by 1.
10. Calculate final = present × 100 / total and display the value of extra and final.
11. Stop.

### 6. Pseudocode

```text
BEGIN
    SET SCENARIOS = list of (name, attend_part, block):
        ("Attend every class", 1, 1),
        ("Attend 9 out of every 10 classes", 9, 10),
        ("Attend 4 out of every 5 classes", 4, 5)
    READ held, attended, threshold
    SET current = attended * 100 / held
    DISPLAY current
    IF attended * 100 >= threshold * held THEN
        DISPLAY "Already eligible"
    ELSE
        DISPLAY "Below requirement"
        FOR EACH (name, attend_part, block) IN SCENARIOS DO
            IF attend_part * 100 <= threshold * block THEN
                DISPLAY name, "threshold cannot be reached"
            ELSE
                SET present = attended
                SET total = held
                SET extra = 0
                WHILE present * 100 < threshold * total DO
                    IF extra MOD block < attend_part THEN
                        SET present = present + 1
                    END IF
                    SET total = total + 1
                    SET extra = extra + 1
                END WHILE
                SET final = present * 100 / total
                DISPLAY name, extra, final
            END IF
        END FOR
    END IF
END
```

### 7. Working Python Code

File: [`programs/problem_07_attendance_recovery.py`](programs/problem_07_attendance_recovery.py)

```python
# Problem 7: Attendance Recovery Computation
# Each scenario: (description, classes attended in a block, block size)
SCENARIOS = [
    ("Attend every class", 1, 1),
    ("Attend 9 out of every 10 classes", 9, 10),
    ("Attend 4 out of every 5 classes", 4, 5),
]

print("=== Attendance Recovery Computation ===")
held = int(input("Classes held so far: "))
attended = int(input("Classes attended so far: "))
threshold = int(input("Required attendance percentage: "))

current = attended * 100 / held
print(f"Current attendance: {current:.2f}% ({attended}/{held})")

if attended * 100 >= threshold * held:
    print("Already eligible. No recovery classes are required.")
else:
    print(f"Below the {threshold}% requirement. Recovery scenarios:")
    for name, attend_part, block in SCENARIOS:       # tuple unpacking
        if attend_part * 100 <= threshold * block:
            # the attendance rate is not above the threshold: loop would never end
            print(f"  {name}: threshold cannot be reached")
        else:
            present = attended
            total = held
            extra = 0
            while present * 100 < threshold * total:
                if extra % block < attend_part:      # attended this class
                    present = present + 1
                total = total + 1
                extra = extra + 1
            final = present * 100 / total
            print(f"  {name}: {extra} classes needed (final {final:.2f}%)")
```

### 8. Test Cases

| Test Case | Input | Expected Output | Actual Output | Status |
|-----------|-------|-----------------|---------------|--------|
| 1 | 40 held, 26 attended, 75% required<br><code>Input: 40, 26, 75</code> | <code>Current attendance: 65.00% (26/40)</code><br><code>Attend every class: 16 classes needed (final 75.00%)</code><br><code>Attend 9 out of every 10 classes: 24 classes needed (final 75.00%)</code><br><code>Attend 4 out of every 5 classes: 64 classes needed (final 75.00%)</code> | <code>Current attendance: 65.00% (26/40)</code><br><code>Attend every class: 16 classes needed (final 75.00%)</code><br><code>Attend 9 out of every 10 classes: 24 classes needed (final 75.00%)</code><br><code>Attend 4 out of every 5 classes: 64 classes needed (final 75.00%)</code> | PASS |
| 2 | Already eligible: 50 held, 45 attended, 75%<br><code>Input: 50, 45, 75</code> | <code>Current attendance: 90.00% (45/50)</code><br><code>Already eligible. No recovery classes are required.</code> | <code>Current attendance: 90.00% (45/50)</code><br><code>Already eligible. No recovery classes are required.</code> | PASS |
| 3 | Boundary: 40 held, 30 attended, 75% (exactly 75%)<br><code>Input: 40, 30, 75</code> | <code>Current attendance: 75.00% (30/40)</code><br><code>Already eligible. No recovery classes are required.</code> | <code>Current attendance: 75.00% (30/40)</code><br><code>Already eligible. No recovery classes are required.</code> | PASS |
| 4 | High threshold: 40 held, 20 attended, 90%<br><code>Input: 40, 20, 90</code> | <code>Current attendance: 50.00% (20/40)</code><br><code>Attend every class: 160 classes needed (final 90.00%)</code><br><code>Attend 9 out of every 10 classes: threshold cannot be reached</code><br><code>Attend 4 out of every 5 classes: threshold cannot be reached</code> | <code>Current attendance: 50.00% (20/40)</code><br><code>Attend every class: 160 classes needed (final 90.00%)</code><br><code>Attend 9 out of every 10 classes: threshold cannot be reached</code><br><code>Attend 4 out of every 5 classes: threshold cannot be reached</code> | PASS |
| 5 | Zero attendance so far: 30 held, 0 attended, 75%<br><code>Input: 30, 0, 75</code> | <code>Current attendance: 0.00% (0/30)</code><br><code>Attend every class: 90 classes needed (final 75.00%)</code> | <code>Current attendance: 0.00% (0/30)</code><br><code>Attend every class: 90 classes needed (final 75.00%)</code> | PASS |

### 9. Output Screenshots

![Output Screenshot - Problem 7 (Test Case 1: 40 held, 26 attended, 75% required)](assets/screenshots/p07_test1.png)

*Figure: Output Screenshot - Problem 7 (Test Case 1: 40 held, 26 attended, 75% required)*

![Output Screenshot - Problem 7 (Test Case 4: High threshold: 40 held, 20 attended, 90%)](assets/screenshots/p07_test4.png)

*Figure: Output Screenshot - Problem 7 (Test Case 4: High threshold: 40 held, 20 attended, 90%)*

### 10. Conclusion

The attendance recovery computation was implemented using integer arithmetic, a list of tuples, tuple unpacking, a for loop and a while loop. The program determined the minimum number of future classes for each attendance scenario and avoided an infinite loop when the threshold could not be reached. The results for all five test cases agreed with the expected values, so the objective was achieved.

---

## Problem 8: Food Waste Monitoring System

*Case Study No. 53 - Concepts: Lists, loops, conditions, percentage calculation, formatted output*

### 1. Problem Statement

Write a Python program for a campus canteen to monitor food waste. The user enters the number of days and, for each day, the number of meals prepared, meals served and meals left over. A day's record is invalid if (served + leftover) exceeds the meals prepared; invalid days must be displayed as INVALID RECORD and excluded from all calculations. For each valid day the program must calculate the waste percentage (leftover × 100 / prepared) and mark the day as EXCEEDS LIMIT if the waste is more than the acceptable limit of 10%. After the daily table, the program must display the overall waste percentage for all valid days, the number of days above the limit and the day with the highest waste percentage. If there is no valid record, it must display a suitable message.

### 2. Objective

- To store related data in parallel lists and access it by index.
- To calculate percentages and accumulate totals using loops.
- To combine validation, comparison and maximum-tracking logic in one loop.
- To produce a formatted report with aligned columns.

### 3. Assumptions

- The number of days is a positive whole number.
- Meals prepared, served and leftover are non-negative whole numbers, and meals prepared is greater than zero.
- The acceptable waste limit is 10%; a day is flagged only when the waste is strictly greater than 10%.
- Invalid records are excluded from totals and from the highest-waste comparison.
- The program assumes that the user enters valid input according to the problem statement.

### 4. Flowchart

The flowchart is split into parts for readability; the grey circles labelled A and B are connectors that join the parts.

![Flowchart - Problem 8 (Part 1 of 3)](assets/flowcharts/p08_flow1.png)

*Figure: Flowchart - Problem 8 (Part 1 of 3)*

![Flowchart - Problem 8 (Part 2 of 3)](assets/flowcharts/p08_flow2.png)

*Figure: Flowchart - Problem 8 (Part 2 of 3)*

![Flowchart - Problem 8 (Part 3 of 3)](assets/flowcharts/p08_flow3.png)

*Figure: Flowchart - Problem 8 (Part 3 of 3)*

### 5. Algorithm

1. Start.
2. Read the number of days and create three empty lists for prepared, served and leftover meals.
3. For each day, read meals prepared, served and leftover and append them to the lists.
4. Set total_prepared = 0, total_leftover = 0, exceeding_days = 0, worst_day = 0 and worst_waste = −1.
5. For each index i from 0 to days − 1, read the three values at index i.
6. If served + leftover is greater than prepared, display the row as INVALID RECORD and go to the next day.
7. Otherwise calculate waste = leftover × 100 / prepared and add prepared and leftover to the running totals.
8. If waste is greater than 10, set the status to EXCEEDS LIMIT and increase exceeding_days; otherwise set the status to OK.
9. If waste is greater than worst_waste, set worst_waste = waste and worst_day = i + 1.
10. Display the row containing the day, meals prepared, served, leftover, waste percentage and status.
11. After all days, if total_prepared > 0, display the overall waste percentage, the number of days above the limit and the highest-waste day; otherwise display that there are no valid records.
12. Stop.

### 6. Pseudocode

```text
BEGIN
    SET WASTE_LIMIT = 10
    READ days
    SET prepared_list, served_list, leftover_list = empty lists
    FOR day = 1 TO days DO
        READ prepared, served, leftover
        ADD the three values TO their lists
    END FOR
    SET total_prepared = 0, total_leftover = 0
    SET exceeding_days = 0, worst_day = 0, worst_waste = -1
    FOR i = 0 TO days - 1 DO
        SET prepared, served, leftover = values at index i
        IF served + leftover > prepared THEN
            DISPLAY row with "INVALID RECORD"
        ELSE
            SET waste = leftover * 100 / prepared
            SET total_prepared = total_prepared + prepared
            SET total_leftover = total_leftover + leftover
            IF waste > WASTE_LIMIT THEN
                SET status = "EXCEEDS LIMIT"
                SET exceeding_days = exceeding_days + 1
            ELSE
                SET status = "OK"
            END IF
            IF waste > worst_waste THEN
                SET worst_waste = waste
                SET worst_day = i + 1
            END IF
            DISPLAY row with waste and status
        END IF
    END FOR
    IF total_prepared > 0 THEN
        SET overall = total_leftover * 100 / total_prepared
        DISPLAY overall, exceeding_days, worst_day, worst_waste
    ELSE
        DISPLAY "No valid records to analyse"
    END IF
END
```

### 7. Working Python Code

File: [`programs/problem_08_food_waste_monitoring.py`](programs/problem_08_food_waste_monitoring.py)

```python
# Problem 8: Food Waste Monitoring System
WASTE_LIMIT = 10.0

print("=== Food Waste Monitoring System ===")
days = int(input("Number of days: "))

prepared_list = []
served_list = []
leftover_list = []
for day in range(1, days + 1):
    prepared_list.append(int(input(f"Day {day} - meals prepared : ")))
    served_list.append(int(input(f"Day {day} - meals served   : ")))
    leftover_list.append(int(input(f"Day {day} - meals leftover : ")))

print()
print(f"{'Day':<5}{'Prepared':>10}{'Served':>8}{'Leftover':>10}{'Waste %':>10}  Status")
print("-" * 60)

total_prepared = 0
total_leftover = 0
exceeding_days = 0
worst_day = 0
worst_waste = -1.0

for i in range(days):
    prepared = prepared_list[i]
    served = served_list[i]
    leftover = leftover_list[i]
    if served + leftover > prepared:
        print(f"{i + 1:<5}{prepared:>10}{served:>8}{leftover:>10}{'--':>10}  INVALID RECORD")
    else:
        waste = leftover * 100 / prepared
        total_prepared = total_prepared + prepared
        total_leftover = total_leftover + leftover
        if waste > WASTE_LIMIT:
            status = "EXCEEDS LIMIT"
            exceeding_days = exceeding_days + 1
        else:
            status = "OK"
        if waste > worst_waste:
            worst_waste = waste
            worst_day = i + 1
        print(f"{i + 1:<5}{prepared:>10}{served:>8}{leftover:>10}{waste:>10.2f}  {status}")

print("-" * 60)
if total_prepared > 0:
    overall = total_leftover * 100 / total_prepared
    print(f"Overall waste        : {overall:.2f}%")
    print(f"Days above 10% limit : {exceeding_days}")
    print(f"Highest waste day    : Day {worst_day} ({worst_waste:.2f}%)")
else:
    print("No valid records to analyse.")
```

### 8. Test Cases

| Test Case | Input | Expected Output | Actual Output | Status |
|-----------|-------|-----------------|---------------|--------|
| 1 | 3 days: (200,185,15) (150,130,20) (100,90,10)<br><code>Input: 3, 200, 185, 15, 150, 130, 20, 100, 90, 10</code> | <code>1 200 185 15 7.50 OK</code><br><code>2 150 130 20 13.33 EXCEEDS LIMIT</code><br><code>3 100 90 10 10.00 OK</code><br><code>Overall waste : 10.00%</code><br><code>Days above 10% limit : 1</code><br><code>Highest waste day : Day 2 (13.33%)</code> | <code>1           200     185        15      7.50  OK</code><br><code>2           150     130        20     13.33  EXCEEDS LIMIT</code><br><code>3           100      90        10     10.00  OK</code><br><code>Overall waste        : 10.00%</code><br><code>Days above 10% limit : 1</code><br><code>Highest waste day    : Day 2 (13.33%)</code> | PASS |
| 2 | Invalid day excluded: (100,95,10) (50,45,5)<br><code>Input: 2, 100, 95, 10, 50, 45, 5</code> | <code>1 100 95 10 -- INVALID RECORD</code><br><code>2 50 45 5 10.00 OK</code><br><code>Overall waste : 10.00%</code><br><code>Highest waste day : Day 2 (10.00%)</code> | <code>1           100      95        10        --  INVALID RECORD</code><br><code>2            50      45         5     10.00  OK</code><br><code>Overall waste        : 10.00%</code><br><code>Highest waste day    : Day 2 (10.00%)</code> | PASS |
| 3 | Zero waste: (80,80,0)<br><code>Input: 1, 80, 80, 0</code> | <code>1 80 80 0 0.00 OK</code><br><code>Overall waste : 0.00%</code><br><code>Highest waste day : Day 1 (0.00%)</code> | <code>1            80      80         0      0.00  OK</code><br><code>Overall waste        : 0.00%</code><br><code>Highest waste day    : Day 1 (0.00%)</code> | PASS |
| 4 | Only invalid record: (10,8,5)<br><code>Input: 1, 10, 8, 5</code> | <code>1 10 8 5 -- INVALID RECORD</code><br><code>No valid records to analyse.</code> | <code>1            10       8         5        --  INVALID RECORD</code><br><code>No valid records to analyse.</code> | PASS |
| 5 | Just above the limit: (1000,890,101)<br><code>Input: 1, 1000, 890, 101</code> | <code>1 1000 890 101 10.10 EXCEEDS LIMIT</code><br><code>Days above 10% limit : 1</code> | <code>1          1000     890       101     10.10  EXCEEDS LIMIT</code><br><code>Days above 10% limit : 1</code> | PASS |

### 9. Output Screenshots

![Output Screenshot - Problem 8 (Test Case 1: 3 days: (200,185,15) (150,130,20) (100,90,10))](assets/screenshots/p08_test1.png)

*Figure: Output Screenshot - Problem 8 (Test Case 1: 3 days: (200,185,15) (150,130,20) (100,90,10))*

![Output Screenshot - Problem 8 (Test Case 2: Invalid day excluded: (100,95,10) (50,45,5))](assets/screenshots/p08_test2.png)

*Figure: Output Screenshot - Problem 8 (Test Case 2: Invalid day excluded: (100,95,10) (50,45,5))*

### 10. Conclusion

The food waste monitoring system was implemented using parallel lists, loops, conditional statements and formatted output. The program calculated waste percentages, excluded invalid records, flagged days above the 10% limit (treating exactly 10% as acceptable) and identified the highest-waste day. All test cases matched the displayed output, so the objective was achieved.

---

## Problem 9: Student Marks Matrix Analysis

*Case Study No. 42 - Concepts: Nested lists, nested loops, row-wise and column-wise statistics*

### 1. Problem Statement

Write a Python program to analyse a matrix of student marks. The user enters the number of students, the number of subjects, the subject names, and then the name of each student followed by the marks (out of 100) in every subject. The marks must be stored as a nested list in which each inner list represents one student. The program must display the marks matrix with the total and average of each student (row-wise statistics), the average mark of each subject (column-wise statistics), the top performer(s) — all students sharing the highest total must be listed — and every subject whose class average is below 50. If no subject has an average below 50, a suitable message must be displayed.

### 2. Objective

- To represent a table of data as a nested list (list of lists) and access elements as marks[i][j].
- To compute row-wise and column-wise statistics using nested loops.
- To find the maximum value and report all items that share it (tie handling).
- To build and print aligned tables using string formatting.

### 3. Assumptions

- The number of students and subjects are positive whole numbers.
- Marks are whole numbers between 0 and 100.
- Student and subject names are single words of at most 8 characters so that the table stays aligned.
- A subject is low-performing only when its average is strictly below 50.
- The program assumes that the user enters valid input according to the problem statement.

### 4. Flowchart

The flowchart is split into parts for readability; the grey circles labelled A and B are connectors that join the parts.

![Flowchart - Problem 9 (Part 1 of 3)](assets/flowcharts/p09_flow1.png)

*Figure: Flowchart - Problem 9 (Part 1 of 3)*

![Flowchart - Problem 9 (Part 2 of 3)](assets/flowcharts/p09_flow2.png)

*Figure: Flowchart - Problem 9 (Part 2 of 3)*

![Flowchart - Problem 9 (Part 3 of 3)](assets/flowcharts/p09_flow3.png)

*Figure: Flowchart - Problem 9 (Part 3 of 3)*

### 5. Algorithm

1. Start.
2. Read the number of students and the number of subjects.
3. Read the name of each subject into the list **subject_names**.
4. For each student, read the name and then read the marks in every subject into a list **row**; append **row** to the nested list **marks**.
5. Set highest = −1. For each row in **marks**, add all its values to obtain the total, append the total to **row_totals** and, if total > highest, set highest = total.
6. For each subject index j, add marks[i][j] for every student i and append the sum to **column_totals**.
7. Display the table header and, for each student, the name, the marks, the total and the average (total / number of subjects).
8. Display the average of every subject (column total / number of students).
9. For each student, if the total equals **highest**, display the student as a top performer.
10. Set low_found = False. For each subject, calculate the average; if it is less than 50, display it as low-performing and set low_found = True.
11. If low_found is still False, display that no subject has an average below 50.
12. Stop.

### 6. Pseudocode

```text
BEGIN
    SET LOW_AVERAGE = 50
    READ student_count, subject_count
    SET subject_names = empty list
    FOR j = 0 TO subject_count - 1 DO
        READ name AND ADD TO subject_names
    END FOR
    SET student_names = empty list, marks = empty list
    FOR i = 0 TO student_count - 1 DO
        READ student name AND ADD TO student_names
        SET row = empty list
        FOR j = 0 TO subject_count - 1 DO
            READ value AND ADD TO row
        END FOR
        ADD row TO marks
    END FOR
    SET row_totals = empty list, highest = -1
    FOR EACH row IN marks DO
        SET total = 0
        FOR EACH value IN row DO
            SET total = total + value
        END FOR
        ADD total TO row_totals
        IF total > highest THEN
            SET highest = total
        END IF
    END FOR
    SET column_totals = empty list
    FOR j = 0 TO subject_count - 1 DO
        SET total = 0
        FOR i = 0 TO student_count - 1 DO
            SET total = total + marks[i][j]
        END FOR
        ADD total TO column_totals
    END FOR
    DISPLAY header
    FOR i = 0 TO student_count - 1 DO
        DISPLAY name, marks[i], row_totals[i], row_totals[i] / subject_count
    END FOR
    DISPLAY column_totals[j] / student_count FOR EACH subject j
    FOR i = 0 TO student_count - 1 DO
        IF row_totals[i] = highest THEN
            DISPLAY "Top performer", student_names[i], highest
        END IF
    END FOR
    SET low_found = FALSE
    FOR j = 0 TO subject_count - 1 DO
        SET average = column_totals[j] / student_count
        IF average < LOW_AVERAGE THEN
            DISPLAY "Low-performing subject", subject_names[j], average
            SET low_found = TRUE
        END IF
    END FOR
    IF low_found = FALSE THEN
        DISPLAY "No subject has an average below 50"
    END IF
END
```

### 7. Working Python Code

File: [`programs/problem_09_student_marks_matrix.py`](programs/problem_09_student_marks_matrix.py)

```python
# Problem 9: Student Marks Matrix Analysis
LOW_AVERAGE = 50.0

print("=== Student Marks Matrix Analysis ===")
student_count = int(input("Number of students: "))
subject_count = int(input("Number of subjects: "))

subject_names = []
for j in range(subject_count):
    subject_names.append(input(f"Name of subject {j + 1}: "))

student_names = []
marks = []                                 # nested list: one inner list per student
for i in range(student_count):
    student_names.append(input(f"Name of student {i + 1}: "))
    row = []
    for j in range(subject_count):
        row.append(int(input(f"  Marks in {subject_names[j]}: ")))
    marks.append(row)

# Row-wise totals and the highest total
row_totals = []
highest = -1
for row in marks:
    total = 0
    for value in row:
        total = total + value
    row_totals.append(total)
    if total > highest:
        highest = total

# Column-wise totals
column_totals = []
for j in range(subject_count):
    total = 0
    for i in range(student_count):
        total = total + marks[i][j]
    column_totals.append(total)

# Display the matrix with row statistics
print()
header = f"{'Student':<10}"
for name in subject_names:
    header = header + f"{name:>9}"
header = header + f"{'Total':>8}{'Average':>9}"
print(header)
print("-" * len(header))
for i in range(student_count):
    line = f"{student_names[i]:<10}"
    for value in marks[i]:
        line = line + f"{value:>9}"
    average = row_totals[i] / subject_count
    line = line + f"{row_totals[i]:>8}{average:>9.2f}"
    print(line)
print("-" * len(header))

# Column-wise averages
line = f"{'Average':<10}"
for j in range(subject_count):
    line = line + f"{column_totals[j] / student_count:>9.2f}"
print(line)

# Top performer(s): every student whose total equals the highest total
print()
for i in range(student_count):
    if row_totals[i] == highest:
        print(f"Top performer: {student_names[i]} with total {highest}")

# Subjects whose class average is below the limit
low_found = False
for j in range(subject_count):
    average = column_totals[j] / student_count
    if average < LOW_AVERAGE:
        print(f"Low-performing subject: {subject_names[j]} (average {average:.2f})")
        low_found = True
if not low_found:
    print("No subject has an average below 50.")
```

### 8. Test Cases

| Test Case | Input | Expected Output | Actual Output | Status |
|-----------|-------|-----------------|---------------|--------|
| 1 | 3 students x 3 subjects: Asha, Ravi, Meena<br><code>Input: 3, 3, Maths, Physics, Python, Asha, 80, 70, 90, Ravi, 45, 40, 60, Meena, 90, 35, 85</code> | <code>Asha 80 70 90 240 80.00</code><br><code>Ravi 45 40 60 145 48.33</code><br><code>Meena 90 35 85 210 70.00</code><br><code>Average 71.67 48.33 78.33</code><br><code>Top performer: Asha with total 240</code><br><code>Low-performing subject: Physics (average 48.33)</code> | <code>Asha             80       70       90     240    80.00</code><br><code>Ravi             45       40       60     145    48.33</code><br><code>Meena            90       35       85     210    70.00</code><br><code>Average       71.67    48.33    78.33</code><br><code>Top performer: Asha with total 240</code><br><code>Low-performing subject: Physics (average 48.33)</code> | PASS |
| 2 | Tie for top performer: A (60,40) and B (50,50)<br><code>Input: 2, 2, Maths, Lab, A, 60, 40, B, 50, 50</code> | <code>Top performer: A with total 100</code><br><code>Top performer: B with total 100</code><br><code>Low-performing subject: Lab (average 45.00)</code> | <code>Top performer: A with total 100</code><br><code>Top performer: B with total 100</code><br><code>Low-performing subject: Lab (average 45.00)</code> | PASS |
| 3 | Boundary: class average exactly 50 in one subject<br><code>Input: 2, 1, Maths, P, 40, Q, 60</code> | <code>Average 50.00</code><br><code>Top performer: Q with total 60</code><br><code>No subject has an average below 50.</code> | <code>Average       50.00</code><br><code>Top performer: Q with total 60</code><br><code>No subject has an average below 50.</code> | PASS |
| 4 | Every subject below 50: Ali (30,40), Sam (20,45)<br><code>Input: 2, 2, Maths, Physics, Ali, 30, 40, Sam, 20, 45</code> | <code>Top performer: Ali with total 70</code><br><code>Low-performing subject: Maths (average 25.00)</code><br><code>Low-performing subject: Physics (average 42.50)</code> | <code>Top performer: Ali with total 70</code><br><code>Low-performing subject: Maths (average 25.00)</code><br><code>Low-performing subject: Physics (average 42.50)</code> | PASS |

### 9. Output Screenshots

![Output Screenshot - Problem 9 (Test Case 1: 3 students x 3 subjects: Asha, Ravi, Meena)](assets/screenshots/p09_test1.png)

*Figure: Output Screenshot - Problem 9 (Test Case 1: 3 students x 3 subjects: Asha, Ravi, Meena)*

![Output Screenshot - Problem 9 (Test Case 2: Tie for top performer: A (60,40) and B (50,50))](assets/screenshots/p09_test2.png)

*Figure: Output Screenshot - Problem 9 (Test Case 2: Tie for top performer: A (60,40) and B (50,50))*

### 10. Conclusion

The student marks matrix analysis was implemented using a nested list, nested loops, conditional statements and formatted output. Row-wise totals and averages, column-wise averages, tied top performers and low-performing subjects were all computed correctly, including the boundary case of an average of exactly 50. All test cases matched the output, so the objective was achieved.

---

## Problem 10: Text Compression Using Character Runs

*Case Study No. 35 - Concepts: Strings, indexing, loops, conditions, concatenation*

### 1. Problem Statement

Write a Python program that compresses a string using run-length encoding. The user enters a non-empty string; if an empty string is entered, the program must display an error message and ask again. The program must group consecutive repeated characters and replace every group by the character followed by the number of times it occurs (for example, aaabbbbcc becomes a3b4c2). The comparison is case-sensitive. The program must then display the original and encoded strings with their lengths, and compare the lengths. If the encoded string is shorter, the program must report the number of characters saved and the percentage saved; otherwise, it must report that compression is not beneficial and by how many characters the encoded string is longer.

### 2. Objective

- To traverse a string using indexing and compare adjacent characters.
- To build a new string using concatenation and convert numbers to text with str().
- To use a **while** loop for input validation and a **for** loop for processing.
- To compare lengths and compute a percentage in order to make a decision.

### 3. Assumptions

- The input is a non-empty string; an empty input is rejected and requested again.
- Upper-case and lower-case letters are treated as different characters.
- Run counts of 10 or more are written with all their digits (for example, a12).
- Compression is considered beneficial only when the encoded string is strictly shorter than the original.
- The program assumes that the user enters valid input according to the problem statement.

### 4. Flowchart

The flowchart is split into parts for readability; the grey circles labelled A and B are connectors that join the parts.

![Flowchart - Problem 10 (Part 1 of 2)](assets/flowcharts/p10_flow1.png)

*Figure: Flowchart - Problem 10 (Part 1 of 2)*

![Flowchart - Problem 10 (Part 2 of 2)](assets/flowcharts/p10_flow2.png)

*Figure: Flowchart - Problem 10 (Part 2 of 2)*

### 5. Algorithm

1. Start.
2. Read the string **text**.
3. While **text** is empty, display an error message and read the string again.
4. Set encoded = "", count = 1 and i = 1.
5. While i < length of text, repeat steps 6 to 8.
6. If text[i] is equal to text[i − 1], increase count by 1.
7. Otherwise append text[i − 1] followed by the text form of count to encoded, and reset count = 1.
8. Increase i by 1.
9. After the loop, append the last character of text and the text form of count to encoded.
10. Calculate original_length and encoded_length and display both strings with their lengths.
11. If encoded_length < original_length, calculate saved and percent, and display that compression is beneficial.
12. Otherwise calculate extra = encoded_length − original_length and display that compression is not beneficial.
13. Stop.

### 6. Pseudocode

```text
BEGIN
    READ text
    WHILE text IS EMPTY DO
        DISPLAY "The string cannot be empty"
        READ text
    END WHILE
    SET encoded = ""
    SET count = 1
    FOR i = 1 TO LENGTH(text) - 1 DO
        IF text[i] = text[i - 1] THEN
            SET count = count + 1
        ELSE
            SET encoded = encoded + text[i - 1] + TEXT(count)
            SET count = 1
        END IF
    END FOR
    SET encoded = encoded + text[LENGTH(text) - 1] + TEXT(count)
    SET original_length = LENGTH(text)
    SET encoded_length = LENGTH(encoded)
    DISPLAY text, original_length, encoded, encoded_length
    IF encoded_length < original_length THEN
        SET saved = original_length - encoded_length
        SET percent = saved * 100 / original_length
        DISPLAY "Compression is beneficial", saved, percent
    ELSE
        SET extra = encoded_length - original_length
        DISPLAY "Compression is NOT beneficial", extra
    END IF
END
```

### 7. Working Python Code

File: [`programs/problem_10_text_compression_runs.py`](programs/problem_10_text_compression_runs.py)

```python
# Problem 10: Text Compression Using Character Runs
print("=== Run-Length Text Compression ===")
text = input("Enter the string to compress: ")
while text == "":
    print("The string cannot be empty. Try again.")
    text = input("Enter the string to compress: ")

encoded = ""
count = 1                                    # length of the current run
for i in range(1, len(text)):
    if text[i] == text[i - 1]:
        count = count + 1                    # same character: run continues
    else:
        encoded = encoded + text[i - 1] + str(count)   # run ended: store it
        count = 1
encoded = encoded + text[len(text) - 1] + str(count)   # store the final run

original_length = len(text)
encoded_length = len(encoded)
print(f"Original string : {text} (length {original_length})")
print(f"Encoded string  : {encoded} (length {encoded_length})")

if encoded_length < original_length:
    saved = original_length - encoded_length
    percent = saved * 100 / original_length
    print(f"Compression is beneficial: {saved} characters saved ({percent:.1f}%)")
else:
    extra = encoded_length - original_length
    print(f"Compression is NOT beneficial (encoded string is {extra} character(s) longer)")
```

### 8. Test Cases

| Test Case | Input | Expected Output | Actual Output | Status |
|-----------|-------|-----------------|---------------|--------|
| 1 | aaabbbbcc (runs of different lengths)<br><code>Input: aaabbbbcc</code> | <code>Original string : aaabbbbcc (length 9)</code><br><code>Encoded string : a3b4c2 (length 6)</code><br><code>Compression is beneficial: 3 characters saved (33.3%)</code> | <code>Original string : aaabbbbcc (length 9)</code><br><code>Encoded string  : a3b4c2 (length 6)</code><br><code>Compression is beneficial: 3 characters saved (33.3%)</code> | PASS |
| 2 | abc (no repeated characters)<br><code>Input: abc</code> | <code>Encoded string : a1b1c1 (length 6)</code><br><code>Compression is NOT beneficial (encoded string is 3 character(s) longer)</code> | <code>Encoded string  : a1b1c1 (length 6)</code><br><code>Compression is NOT beneficial (encoded string is 3 character(s) longer)</code> | PASS |
| 3 | Twelve a's (run of two digits)<br><code>Input: aaaaaaaaaaaa</code> | <code>Encoded string : a12 (length 3)</code><br><code>Compression is beneficial: 9 characters saved (75.0%)</code> | <code>Encoded string  : a12 (length 3)</code><br><code>Compression is beneficial: 9 characters saved (75.0%)</code> | PASS |
| 4 | AAaa (case-sensitive, equal length)<br><code>Input: AAaa</code> | <code>Encoded string : A2a2 (length 4)</code><br><code>Compression is NOT beneficial (encoded string is 0 character(s) longer)</code> | <code>Encoded string  : A2a2 (length 4)</code><br><code>Compression is NOT beneficial (encoded string is 0 character(s) longer)</code> | PASS |
| 5 | Empty input rejected, then zz<br><code>Input: &lt;Enter&gt;, zz</code> | <code>The string cannot be empty. Try again.</code><br><code>Encoded string : z2 (length 2)</code> | <code>The string cannot be empty. Try again.</code><br><code>Encoded string  : z2 (length 2)</code> | PASS |

### 9. Output Screenshots

![Output Screenshot - Problem 10 (Test Case 1: aaabbbbcc (runs of different lengths))](assets/screenshots/p10_test1.png)

*Figure: Output Screenshot - Problem 10 (Test Case 1: aaabbbbcc (runs of different lengths))*

![Output Screenshot - Problem 10 (Test Case 2: abc (no repeated characters))](assets/screenshots/p10_test2.png)

*Figure: Output Screenshot - Problem 10 (Test Case 2: abc (no repeated characters))*

### 10. Conclusion

Run-length text compression was implemented using string indexing, adjacent-character comparison, loops, concatenation and conditional statements. The program encoded runs correctly (including multi-digit counts), rejected empty input and correctly identified when encoding is not beneficial, such as for abc and AAaa. All test cases matched the output, so the objective was achieved.

---

## Test Execution Summary

| Problem | Program | Test cases | Passed |
|---------|---------|-----------:|-------:|
| Problem 1: Password Policy Validation Engine | `problem_01_password_policy_validation.py` | 6 | 6 |
| Problem 2: Multi-Stage Examination Eligibility System | `problem_02_exam_eligibility_system.py` | 5 | 5 |
| Problem 3: Tuple-Based Product Catalogue Audit | `problem_03_product_catalogue_audit.py` | 5 | 5 |
| Problem 4: ATM Transaction Sequence Simulation | `problem_04_atm_transaction_simulation.py` | 4 | 4 |
| Problem 5: Advanced Numeric Hollow Diamond Pattern Generator | `problem_05_numeric_hollow_diamond.py` | 5 | 5 |
| Problem 6: Bus Passenger Occupancy Simulation | `problem_06_bus_passenger_occupancy.py` | 4 | 4 |
| Problem 7: Attendance Recovery Computation | `problem_07_attendance_recovery.py` | 5 | 5 |
| Problem 8: Food Waste Monitoring System | `problem_08_food_waste_monitoring.py` | 5 | 5 |
| Problem 9: Student Marks Matrix Analysis | `problem_09_student_marks_matrix.py` | 4 | 4 |
| Problem 10: Text Compression Using Character Runs | `problem_10_text_compression_runs.py` | 5 | 5 |
| **Total** | | **48** | **48** |


This unit is basically teaching you **how Salesforce stores and organizes information**. Once you understand objects and fields, a lot of Salesforce starts making sense instead of looking like a spreadsheet designed by a committee.

# 1. 🧠 What is an Object in Salesforce?

Think of a **Salesforce Object = a category/table where Salesforce stores a particular type of information.**

For example:

| Object          | Stores information about           |
| --------------- | ---------------------------------- |
| **Account**     | Companies/customers                |
| **Contact**     | People                             |
| **Lead**        | Potential customers                |
| **Opportunity** | Potential sales/deals              |
| **Case**        | Customer problems/support requests |

An object contains **records**.

For example, the **Account** object could contain:

```text
Account Object
│
├── Apple
├── Microsoft
├── Amazon
└── Tesla
```

Each company is a **record**.

And each record has **fields** containing specific information:

```text
Account: Tesla

Name: Tesla
Industry: Automotive
Phone: 123456789
Website: tesla.com
```

So remember:

> **Object = category/table**
> **Record = one item inside that category**
> **Field = a piece of information about that item**

This is one of the most important Salesforce concepts. Get this right and the rest becomes considerably less annoying.

---

# 2. 🎯 Why do we use Objects?

Objects let Salesforce organize business data in a structured way.

Imagine a company has:

* 10,000 customers
* 50,000 contacts
* 5,000 sales opportunities
* 20,000 customer support cases

You don't want all of that information dumped into one enormous spreadsheet called `FINAL_CUSTOMER_DATA_v7_REAL_FINAL.xlsx`.

Salesforce separates the information into objects.

For example:

```text
ACCOUNT
   ↓
Company information

CONTACT
   ↓
People who work at those companies

OPPORTUNITY
   ↓
Potential sales

CASE
   ↓
Customer problems
```

This makes it possible to:

* Find information quickly
* Search and filter records
* Create reports
* Create dashboards
* Automate business processes
* Connect related information
* Control who can access information

### Real-world example

Suppose you're working for a software company.

You have:

**Account**

> Microsoft

**Contacts**

> Satya → Microsoft
> Sarah → Microsoft

**Opportunities**

> Microsoft Software Deal → $100,000

**Cases**

> Microsoft → Login problem

Salesforce can connect these records so employees can see the bigger picture.

---

# 3. 🏛️ Standard Objects vs Custom Objects

This is one of the main things Trailhead wants you to understand.

## Standard Objects

**Standard objects are objects Salesforce provides for you.**

They're already built into Salesforce.

Examples:

* Account
* Contact
* Lead
* Opportunity
* Case
* Campaign

Think:

> **Standard Object = Salesforce built it for you.**

For example, Salesforce already knows companies need to store customer information, so it provides the **Account** object.

You don't need to create an Account object yourself.

---

## Custom Objects

A **custom object is an object that you create yourself** to store information specific to your business.

Think:

> **Custom Object = “Salesforce doesn't have exactly what I need, so I'll create it.”**

### Example

Suppose you run a university.

Salesforce has standard objects like:

```text
Account
Contact
Lead
Opportunity
```

But your university needs to track:

```text
Students
Courses
Professors
Exams
Scholarships
```

Salesforce doesn't necessarily give you a perfect standard object for every one of those things.

So you can create custom objects such as:

```text
Student
Course
Professor
Exam
```

Now Salesforce can store that information properly.

---

# 4. 🆚 Standard vs Custom

| Standard Object               | Custom Object                        |
| ----------------------------- | ------------------------------------ |
| Provided by Salesforce        | Created by your organization         |
| Already exists                | You create it                        |
| Designed for common CRM needs | Designed for specific business needs |
| Example: Account              | Example: Student                     |
| Example: Contact              | Example: Vehicle                     |

### Easy memory trick

**Standard = Salesforce's stuff**

**Custom = Your stuff**

---

# 5. 🛠️ How do you create a Custom Object?

If you actually needed to create one in Salesforce:

### Step 1

Go to **Setup**.

### Step 2

Search for:

**Object Manager**

### Step 3

Click **Object Manager**.

You'll see Salesforce's objects.

### Step 4

Click:

**Create → Custom Object**

### Step 5

Enter the object information.

For example:

```text
Label: Student
Plural Label: Students
Object Name: Student
```

Salesforce will use this information to create the object.

### Step 6

Configure additional options if needed.

For example:

* Allow Reports
* Allow Search
* Track Activities
* Launch New Custom Tab Wizard

### Step 7

Click **Save**.

You now have something like:

```text
Student Object
│
├── Student 001
├── Student 002
├── Student 003
└── Student 004
```

You can then add fields to the object.

And that's where the next objective comes in.

---

# 6. 🧩 What are Fields?

If an **object is a table**, fields are basically its **columns**.

Suppose you have a Student object:

| Name  | Age | Email                                     | Course           |
| ----- | --: | ----------------------------------------- | ---------------- |
| Rahul |  20 | [rahul@email.com](mailto:rahul@email.com) | Computer Science |
| Priya |  21 | [priya@email.com](mailto:priya@email.com) | Business         |

Here:

* `Name` = field
* `Age` = field
* `Email` = field
* `Course` = field

Each student is a **record**.

So:

```text
OBJECT
   ↓
Student

RECORD
   ↓
Rahul

FIELDS
   ↓
Name
Age
Email
Course
```

---

# 7. 🧰 Types of Custom Fields

This objective says:

> "List the types of custom fields an object can have."

Basically, Salesforce gives you different **field types**, depending on what kind of information you want to store.

The important ones are:

### 1. Text

Stores normal text.

Example:

```text
Nickname: Johnny
```

Use it when you need words or short text.

---

### 2. Number

Stores numbers.

Example:

```text
Number of Employees: 500
```

Useful for quantities.

---

### 3. Currency

Stores money.

Example:

```text
Annual Revenue: $2,500,000
```

Useful for financial values.

---

### 4. Checkbox

Stores **True/False** or **Yes/No**.

Example:

```text
Is Student Active? ☑
```

If checked:

> Yes

If unchecked:

> No

---

### 5. Date

Stores a date.

Example:

```text
Enrollment Date: 30/08/2026
```

Useful for things like:

* Birth date
* Start date
* Contract date
* Due date

---

### 6. Date/Time

Stores both a date **and a specific time**.

Example:

```text
Meeting:
30/08/2026 3:30 PM
```

Useful when the exact time matters.

---

### 7. Email

Stores email addresses.

Example:

```text
Email: student@example.com
```

Salesforce can recognize it as an email field.

---

### 8. Phone

Stores phone numbers.

Example:

```text
Phone: +91 98765 43210
```

---

### 9. URL

Stores website addresses.

Example:

```text
Website: https://example.com
```

---

### 10. Picklist

This is **very important**.

A picklist gives users a predefined list of choices.

Example:

```text
Status:
[ Active ▼ ]

Options:
- Active
- Inactive
- Graduated
- Suspended
```

Instead of allowing users to type whatever they want.

Without a picklist:

```text
Active
active
ACTIVE
Currently active
yes active
```

Human beings have somehow managed to make capitalization a data-quality problem.

With a picklist:

```text
Active
Inactive
Graduated
Suspended
```

Much cleaner.

---

### 11. Multi-Select Picklist

Similar to a picklist, except the user can select **multiple options**.

Example:

```text
Skills:

☑ Java
☑ Python
☐ C++
☑ JavaScript
```

Useful when one record can have multiple values.

---

### 12. Long Text Area

Used when you need to store a large amount of text.

Example:

```text
Description:

Student has completed the first year...
```

Useful for:

* Notes
* Descriptions
* Comments
* Detailed explanations

---

### 13. Lookup Relationship

This field connects one object to another.

Example:

```text
Student → University
```

A Student record could have:

```text
University: Mumbai University
```

The field creates a relationship between the two objects.

You'll learn relationships more deeply in later units.

---

### 14. Master-Detail Relationship

Another type of relationship between objects.

It creates a **stronger dependency** between the two records.

Example:

```text
Order
  ↓
Order Items
```

An Order Item belongs to an Order.

Master-detail relationships have additional behavior involving things like:

* Record ownership
* Security
* Deletion
* Roll-up summaries

Again, this becomes much easier once you study relationships.

---

# 8. 🌍 Real-World Example

Imagine you're building Salesforce for a **car dealership**.

Salesforce already gives you:

```text
Account
Contact
Lead
Opportunity
```

But the dealership needs to track individual cars.

So you create:

```text
Custom Object: Vehicle
```

Then add custom fields:

| Field             | Type      | Example       |
| ----------------- | --------- | ------------- |
| Vehicle Name      | Text      | BMW X5        |
| Price             | Currency  | ₹85,00,000    |
| Year              | Number    | 2026          |
| Available         | Checkbox  | ✓             |
| Fuel Type         | Picklist  | Petrol        |
| Registration Date | Date      | 15/08/2026    |
| Description       | Long Text | Luxury SUV... |
| Dealership        | Lookup    | Mumbai Branch |

Now Salesforce can represent the dealership's actual business.

You could have:

```text
Vehicle
   │
   ├── BMW X5
   ├── Audi Q7
   └── Mercedes GLE

Contact
   │
   ├── Rahul
   └── Priya

Opportunity
   │
   ├── Rahul's BMW purchase
   └── Priya's Audi purchase
```

And now all these pieces can be connected.

---

# 🧠 The Mental Model You Should Remember

Think of Salesforce like this:

```text
                    SALESFORCE
                        │
          ┌─────────────┼─────────────┐
          ↓             ↓             ↓
       OBJECTS       OBJECTS       OBJECTS
          │
          ↓
       RECORDS
          │
          ↓
        FIELDS
          │
          ↓
      FIELD VALUES
```

For example:

```text
Object: Account
        ↓
Record: Tesla
        ↓
Fields:
   Name       → Tesla
   Industry   → Automotive
   Employees  → 140,000
   Website    → tesla.com
```

### The three things to absolutely know for this unit:

**Object:**

> A place/category for storing a particular type of data.

**Standard Object:**

> An object Salesforce provides.

**Custom Object:**

> An object your organization creates for its own needs.

**Field:**

> A specific piece of information stored on a record.

### One-line takeaway

> **Salesforce uses objects to organize data, records to represent individual things, and fields to describe those things. Standard objects come from Salesforce, while custom objects are built for your business.**

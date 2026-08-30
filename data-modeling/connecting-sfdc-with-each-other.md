
This unit is about **connecting Salesforce objects to each other**. If objects are separate tables, relationships are the bridges between them. Because apparently a CRM becomes useful only after everything is connected to everything else.

# 1. 🧠 What is an Object Relationship?

An **object relationship** tells Salesforce:

> “These two types of records are connected.”

For example:

```text
Account
   │
   └── Contacts
```

An **Account** represents a company, while a **Contact** represents a person.

So:

> Microsoft → Rahul

means Rahul is a contact associated with Microsoft.

Relationships are useful because businesses rarely have isolated information.

A customer has contacts.
A customer can have opportunities.
An opportunity can have products.
A case belongs to a customer.

Relationships let Salesforce understand these connections.

---

# 2. 🔗 Main Types of Relationships

The two relationships this unit focuses on are:

1. **Lookup Relationship**
2. **Master-Detail Relationship**

There's also a concept called **many-to-many**, which Salesforce commonly builds using a **junction object**.

Let's understand the important two first.

---

# 3. 🔎 Lookup Relationship

### Simple meaning

A **lookup relationship** creates a relatively loose connection between two objects.

Think:

> **“This record is associated with that record.”**

The two records can generally exist independently.

### Example

Suppose you have:

```text
Account
   ↓
Acme Corporation

Contact
   ↓
John Smith
```

You can create a lookup field on Contact:

```text
Contact
Company → Acme Corporation
```

Now Salesforce knows:

> John Smith is associated with Acme Corporation.

---

# 4. 🌍 Real-World Lookup Example

Imagine a company selling software.

You have:

### Account

> ABC Technologies

### Contact

> Rahul Sharma

You create:

**Contact → Account Lookup**

So:

```text
Rahul Sharma
       ↓
   works with
       ↓
ABC Technologies
```

If the relationship is removed, Rahul's Contact record can still exist.

That's an important characteristic of a lookup.

---

# 5. 🧠 When Should You Use Lookup?

Use **Lookup** when:

* Two objects need to be associated.
* Neither record should strongly depend on the other.
* The child record should be able to exist independently.
* You don't need the stronger ownership/dependency behavior of master-detail.

### Mental model

> **Lookup = “These things are related.”**

---

# 6. 🛠️ How to Create a Lookup Relationship

Let's say you have:

```text
Student
Course
```

You want each Student to be associated with a Course.

### Step 1

Go to:

**Setup → Object Manager**

### Step 2

Find and select the object where you want the relationship field.

For example:

**Student**

### Step 3

Go to:

**Fields & Relationships**

### Step 4

Click:

**New**

### Step 5

Choose:

**Lookup Relationship**

Then click **Next**.

### Step 6

Choose the object you want to connect to.

For example:

**Course**

So you're creating:

```text
Student → Course
```

### Step 7

Enter the field details.

For example:

```text
Field Label: Course
```

### Step 8

Configure field visibility and page layouts.

### Step 9

Click **Save**.

Now when you create/edit a Student record, you'll have something like:

```text
Student: Rahul

Course: Computer Science
```

The Course field is the relationship.

---

# 7. ✏️ How to Modify a Lookup Relationship

Suppose you already created:

```text
Student → Course
```

and you want to change its configuration.

Go to:

**Setup → Object Manager → Student → Fields & Relationships**

Find the lookup field.

Click its name.

From there, depending on what you need to change, you can modify available settings such as:

* Field description
* Help text
* Relationship-related settings
* Page layout placement
* Field-level visibility

Some fundamental properties cannot simply be changed after creation. In those cases, Salesforce may require you to create a new field instead.

---

# 8. 👑 Master-Detail Relationship

Now we get to the relationship where Salesforce says:

> “These records aren't merely friends. One of them is responsible for the other.”

A **master-detail relationship** creates a **strong dependency** between two objects.

There are two sides:

```text
MASTER
   ↓
DETAIL
```

The **Detail** record depends on the **Master**.

---

# 9. 🌍 Real-World Example

Imagine an order system.

You have:

### Order

> Order #1001

And:

### Order Items

```text
Laptop
Mouse
Keyboard
```

The Order Items belong to the Order.

So:

```text
             ORDER
            #1001
              │
       ┌──────┼──────┐
       ↓      ↓      ↓
    Laptop   Mouse  Keyboard
```

Here, the **Order is the Master**.

The **Order Items are the Details**.

An Order Item doesn't make much sense without its Order.

That's a perfect situation for master-detail.

---

# 10. 🔥 Why Master-Detail Is Different

Master-detail gives Salesforce more control over the relationship.

Important characteristics include:

### 1. Detail depends on Master

The detail record is strongly tied to the master.

### 2. Ownership is inherited

The detail record generally inherits ownership/security behavior from the master.

### 3. Cascade deletion

If the master record is deleted, its detail records can also be deleted.

For example:

```text
Delete Order #1001
       ↓
Order Items associated with it
       ↓
Deleted
```

This makes sense because those order items shouldn't hang around as orphaned records.

### 4. Roll-Up Summary Fields

This is a particularly useful feature.

You can calculate information from detail records on the master.

For example:

```text
Order
   ↓
Order Items

Laptop     ₹80,000
Mouse        ₹2,000
Keyboard     ₹5,000
------------------
Total       ₹87,000
```

The Order can have a **Roll-Up Summary** field showing:

> Total = ₹87,000

That's one of the big reasons to use master-detail.

---

# 11. 🆚 Lookup vs Master-Detail

This is probably the most important comparison in the unit.

| Feature                                 | Lookup       | Master-Detail           |
| --------------------------------------- | ------------ | ----------------------- |
| Relationship strength                   | Loose        | Strong                  |
| Child can generally exist independently | Yes          | No                      |
| Dependency                              | Low          | High                    |
| Ownership                               | Independent  | Inherited from master   |
| Cascade deletion                        | Generally no | Yes                     |
| Roll-up summaries                       | No           | Yes                     |
| Typical use                             | Association  | Parent-child dependency |

### Easy memory trick

**Lookup:**

> “These two records know about each other.”

**Master-detail:**

> “This record belongs to that record.”

---

# 12. 🛠️ How to Create a Master-Detail Relationship

Let's use:

```text
Order
Order Item
```

We want:

```text
Order = Master
Order Item = Detail
```

### Step 1

Go to:

**Setup → Object Manager**

### Step 2

Open:

**Order Item**

### Step 3

Go to:

**Fields & Relationships**

### Step 4

Click:

**New**

### Step 5

Select:

**Master-Detail Relationship**

Click **Next**.

### Step 6

Choose the Master object:

**Order**

Now Salesforce knows:

```text
Order
 ↓
Order Item
```

### Step 7

Configure the relationship field.

For example:

```text
Field Label: Order
```

### Step 8

Configure field-level security and page layouts.

### Step 9

Click **Save**.

Now each Order Item must be associated with an Order.

---

# 13. ✏️ How to Modify a Master-Detail Relationship

Go to:

**Setup → Object Manager → Order Item → Fields & Relationships**

Find the master-detail field and open it.

You can modify settings that Salesforce allows for that relationship.

But here's an important Salesforce detail:

### Converting Master-Detail → Lookup

Salesforce can allow a master-detail relationship to be converted to a lookup **under certain conditions**, particularly when the detail records have appropriate values for the master relationship.

Why?

Because you're weakening the dependency:

```text
Master-Detail
     ↓
Strong dependency

Lookup
     ↓
Looser relationship
```

### Converting Lookup → Master-Detail

This is more restrictive because you're creating a dependency that didn't previously exist.

Salesforce needs to make sure existing records can satisfy the new relationship.

So don't think:

> “I'll just switch the dropdown.”

Salesforce, naturally, has opinions.

---

# 14. 🔄 Many-to-Many Relationships

There's another useful concept you should know.

Suppose:

```text
Students
   ↕
Courses
```

One student can take **many courses**.

One course can have **many students**.

That's a **many-to-many relationship**.

Salesforce commonly handles this using a **junction object**.

For example:

```text
Student
   │
   ↓
Enrollment
   ↑
   │
Course
```

The `Enrollment` object acts as the connector.

Example:

| Student | Course   |
| ------- | -------- |
| Rahul   | Java     |
| Rahul   | Python   |
| Priya   | Java     |
| Priya   | Database |

So:

```text
Rahul → Java
Rahul → Python

Priya → Java
Priya → Database
```

The junction object allows Salesforce to represent all those connections.

Typically, the junction object uses **two master-detail relationships**, one to each parent object.

---

# 15. 🧪 Let's Put Everything Together

Imagine you're building Salesforce for a university.

You have:

### Objects

```text
Student
Course
Enrollment
```

### Relationships

```text
Student
   │
   └──── Lookup ────→ Advisor

Student
   │
   └──── Master-Detail ────→ Enrollment

Course
   │
   └──── Master-Detail ────→ Enrollment
```

The result:

```text
                Student
                  │
                  ↓
             Enrollment
              ↙       ↘
             ↓         ↓
          Student     Course
```

Now Salesforce can understand:

> Rahul is enrolled in Java.

And the Enrollment record can store additional information:

```text
Student: Rahul
Course: Java
Enrollment Date: 15 Aug
Grade: A
```

That's much more powerful than simply storing "Java" in a text field.

---

# 16. 🎯 When Should You Choose Which?

Use **Lookup** when:

> “I just need to associate these records.”

Example:

```text
Contact → Account
```

Use **Master-Detail** when:

> “The child record fundamentally belongs to the parent.”

Example:

```text
Order → Order Items
```

Use a **junction object** when:

> “Both sides can have many related records.”

Example:

```text
Students ↔ Courses
```

---

# 🧠 The Mental Model

Remember this:

```text
LOOKUP
A ─────────→ B
"These are associated."

MASTER-DETAIL
A
│
└──────────→ B
"B belongs to A."

MANY-TO-MANY
A ←── Junction ──→ B
"Many A's can connect to many B's."
```

### The exam/trailhead version

**Lookup relationship**

> A loose association between two objects where the related records can generally exist independently.

**Master-detail relationship**

> A strong parent-child relationship where the detail record depends on the master.

**Junction object**

> An object used to create a many-to-many relationship between two objects.

### One-line takeaway

> **Use Lookup when you need a connection, Master-Detail when you need dependency, and a Junction Object when many records on both sides need to connect.**

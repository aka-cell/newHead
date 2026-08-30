
This unit is about **Roll-Up Summary Fields**. They are one of those Salesforce features that sounds complicated but is basically:

> **“Salesforce, look at all the child records and calculate something for me on the parent record.”**

The important catch is that **Roll-Up Summary Fields work with Master-Detail relationships**. That's the part you really want to remember.

---

# 1. 🧠 What is a Roll-Up Summary Field?

A **Roll-Up Summary Field** calculates information from multiple **detail records** and displays the result on the **master record**.

Think:

```text id="j6f2sy"
             MASTER
             Order
               │
       ┌───────┼───────┐
       ↓       ↓       ↓
     Detail  Detail  Detail
      Item    Item    Item
```

Suppose an Order contains:

```text id="2t8f7m"
Laptop       ₹80,000
Mouse         ₹2,000
Keyboard      ₹5,000
```

A roll-up summary can calculate:

```text id="6u4d8w"
Total Order Amount
       ↓
₹87,000
```

The calculation happens on the **Order**, based on its related **Order Items**.

---

# 2. 🎯 Why Do We Use Roll-Up Summary Fields?

They are useful when you want information from **child records summarized on the parent**.

For example:

### Count

> How many Contacts does this Account have?

```text id="6zq5kd"
Account: ABC Corp

Contacts:
Rahul
Priya
Arjun
Neha

Contact Count = 4
```

### Sum

> What is the total value of all Opportunities?

```text id="k3s4wh"
Opportunities:
₹50,000
₹80,000
₹100,000

Total = ₹230,000
```

### Minimum

> What is the smallest Opportunity?

```text id="8q5qwl"
₹50,000
₹80,000
₹100,000

Minimum = ₹50,000
```

### Maximum

> What is the largest Opportunity?

```text id="c2g9jj"
₹50,000
₹80,000
₹100,000

Maximum = ₹100,000
```

### Average

> What is the average value?

```text id="e9j0si"
₹50,000
₹80,000
₹100,000

Average = ₹76,666.67
```

So the main operations are:

> **COUNT, SUM, MIN, MAX, AVG**

---

# 3. 🔗 Where Can You Use Roll-Up Summary?

Here's the important Salesforce rule:

> **A Roll-Up Summary Field is created on the Master side of a Master-Detail relationship.**

For example:

```text id="p3e8y0"
MASTER
Order
   │
   │ Master-Detail
   ↓
DETAIL
Order Item
```

The Roll-Up Summary Field goes on:

> **Order**

because Order is the **Master**.

You don't normally create the roll-up on the Detail side.

### Mental model

> **Detail records → get summarized → Master record**

---

# 4. 🌍 Real-World Example

Imagine an online store.

You have:

### Order

```text id="k8m7o3"
Order #1001
Customer: Rahul
```

And related Order Items:

```text id="9x2q4s"
Laptop      ₹80,000
Mouse        ₹2,000
Keyboard     ₹5,000
Monitor     ₹20,000
```

You want the Order to automatically display:

```text id="z6s5e7"
Total Order Value = ₹107,000
```

Instead of manually entering that number, you create a **Roll-Up Summary Field**.

Salesforce calculates it from the related detail records.

If you add another item:

> Headphones = ₹3,000

Salesforce updates:

```text id="9d2d0k"
Total Order Value = ₹110,000
```

That's the beauty of it.

---

# 5. 🆚 Roll-Up Summary vs Formula Field

This is **very important**, because these two can look similar.

### Formula Field

Calculates using fields on **the current record** or related data available through supported formula references.

Example:

```text id="3x4z1a"
Quantity × Unit Price
       ↓
Total
```

It's essentially calculating something **from field values**.

---

### Roll-Up Summary

Calculates from **multiple child records**.

Example:

```text id="2w6p1m"
Order
 │
 ├── Item ₹80,000
 ├── Item ₹2,000
 └── Item ₹5,000
       ↓
Roll-Up
       ↓
Total = ₹87,000
```

### Easy memory trick

> **Formula = calculate from fields**

> **Roll-Up = summarize child records**

---

# 6. 🧮 Types of Roll-Up Calculations

When creating a Roll-Up Summary Field, Salesforce gives you different calculation types.

## COUNT

Counts child records.

Example:

```text id="k8j3a0"
Order
 ├── Item
 ├── Item
 └── Item

COUNT = 3
```

---

## SUM

Adds values from a numeric field.

Example:

```text id="y3w8as"
₹10,000
₹20,000
₹30,000

SUM = ₹60,000
```

---

## MIN

Finds the smallest value.

```text id="5q7k4v"
10
20
30

MIN = 10
```

---

## MAX

Finds the largest value.

```text id="7z8h1q"
10
20
30

MAX = 30
```

---

## AVG

Calculates the average.

```text id="2f4k8s"
10
20
30

AVG = 20
```

---

# 7. 🛠️ How to Create a Roll-Up Summary Field

Let's use a realistic example.

We have:

```text id="2z1p4d"
Order
   ↓
Order Item
```

We want:

> Total Order Amount

### Step 1

Go to:

**Setup → Object Manager**

### Step 2

Open the **Master object**.

In our example:

**Order**

Remember:

> The Roll-Up Summary Field goes on the Master.

### Step 3

Go to:

**Fields & Relationships**

### Step 4

Click:

**New**

### Step 5

Select:

**Roll-Up Summary**

Click **Next**.

If you don't see this option, check the relationship. The object must be on the **Master** side of a suitable Master-Detail relationship.

---

# 8. ⚙️ Choose the Detail Object

Salesforce asks which related detail records should be summarized.

For example:

```text id="d3p0s6"
Summarized Object:
Order Item
```

So you're saying:

> "Look at the Order Items belonging to this Order."

---

# 9. 🧮 Choose the Calculation

Next, choose what Salesforce should calculate.

For our example:

**SUM**

Then choose the field to summarize:

> Item Price

So conceptually:

```text id="q8r5j1"
Order
  ↓
Order Items
  ↓
SUM(Item Price)
  ↓
Total Order Amount
```

---

# 10. 🔍 Add Filter Criteria

You can optionally tell Salesforce:

> "Only include certain detail records."

For example, suppose your Order Items have a field:

```text id="0z4w8f"
Status
```

with:

* Active
* Cancelled

You might want the total to include only:

> Active items

So the roll-up becomes:

```text id="6w7c5d"
SUM(Item Price)
WHERE Status = Active
```

Example:

```text id="n7z0py"
Laptop      ₹80,000   Active
Mouse        ₹2,000   Active
Keyboard     ₹5,000   Cancelled

Roll-Up Total = ₹82,000
```

The cancelled item isn't included.

---

# 11. 📝 Give the Field a Name

For example:

```text id="r6j7yw"
Field Label:
Total Order Amount
```

Salesforce creates the field.

Choose the appropriate field formatting/decimal settings.

Then click:

**Next → Save**

Now your Order object has:

```text id="0p0ywx"
Order
────────────────────
Order Number: 1001
Customer: Rahul
Total Order Amount: ₹82,000
```

---

# 12. 🔄 What Happens When Child Records Change?

This is one of the best parts.

Suppose:

```text id="5j9n6f"
Order
   │
   ├── Laptop      ₹80,000
   ├── Mouse        ₹2,000
   └── Keyboard     ₹5,000

Total = ₹87,000
```

You add:

> Monitor = ₹20,000

Salesforce recalculates:

```text id="b8z7t5"
Total = ₹107,000
```

Delete the Mouse:

```text id="8m6x7q"
Total = ₹105,000
```

You don't have to manually update the Total field.

Salesforce handles the calculation.

---

# 13. 🔐 Field-Level Security

Your third learning objective is:

> **Apply field-level security to your roll-up summary field.**

This means controlling **who can see or edit the roll-up field**.

For example, suppose you created:

> Total Order Amount

Maybe everyone should see it.

Or perhaps only managers should see it because it contains sensitive financial information.

Field-level security lets you decide.

---

# 14. 🧠 What is Field-Level Security?

Field-Level Security, or **FLS**, controls:

> **Who can see or edit a particular field.**

For example:

```text id="v6t4r8"
Total Order Amount
       │
 ┌─────┴─────┐
 ↓           ↓
Sales Rep   Manager
   │           │
 Can't see   Can see
```

It's separate from the object's overall permissions.

A user might have access to the **Order object**, but you can still restrict a particular field.

---

# 15. 🛠️ How to Apply Field-Level Security

When creating the Roll-Up Summary Field, Salesforce gives you field visibility options.

You can configure which profiles can see the field.

For example:

```text id="7d5p8x"
Sales User
✓ Visible

Support User
✗ Hidden

Sales Manager
✓ Visible
```

Alternatively, after the field has been created:

### Step 1

Go to:

**Setup → Object Manager → Order**

### Step 2

Go to:

**Fields & Relationships**

### Step 3

Find:

> Total Order Amount

### Step 4

Open the field.

### Step 5

Select:

**Set Field-Level Security**

### Step 6

Choose which profiles should have access.

For example:

```text id="y4x3p1"
Sales User       → Visible
Sales Manager    → Visible
Support User     → Hidden
```

### Step 7

Save.

Now Salesforce controls who can see the roll-up field.

---

# 16. ⚠️ Can Users Edit a Roll-Up Summary Field?

No.

This is important.

A Roll-Up Summary Field is **calculated automatically**.

Users don't manually type:

```text
Total = ₹100,000
```

Salesforce calculates it.

So the security question is primarily about **visibility**, rather than allowing users to directly edit the calculated result.

---

# 17. 🌍 Real-World Use Case

Imagine a company manages projects.

You have:

```text id="3z0x8m"
PROJECT
   │
   ├── TASK
   ├── TASK
   ├── TASK
   └── TASK
```

Each Task has:

> Estimated Hours

You create a Roll-Up Summary on Project:

> **Total Estimated Hours**

using:

```text id="x4k2p7"
SUM(Task.Estimated_Hours)
```

Suppose:

```text id="8m0h4c"
Task 1 → 10 hours
Task 2 → 15 hours
Task 3 → 20 hours

Total Estimated Hours = 45
```

Now the project manager can immediately see:

> **45 total hours**

without manually adding every task.

You could then restrict that field so only project managers and administrators can see it.

---

# 18. 🧠 Roll-Up Summary vs Formula vs Normal Field

This comparison will save you confusion later.

| Field Type          | What it does                                    |
| ------------------- | ----------------------------------------------- |
| **Normal Field**    | User enters a value                             |
| **Formula Field**   | Calculates a value                              |
| **Roll-Up Summary** | Calculates/summarizes values from child records |

Example:

```text id="5s4w2e"
Normal:
Discount = ₹5,000
       ↓
User enters it

Formula:
Net Amount = Amount - Discount
       ↓
Salesforce calculates it

Roll-Up:
Total Order = SUM(Order Items)
       ↓
Salesforce summarizes child records
```

---

# 🧠 The Big Picture

You should be able to visualize the whole concept like this:

```text id="0l1y2a"
                    MASTER
                     Order
                       │
             Master-Detail relationship
                       │
          ┌────────────┼────────────┐
          ↓            ↓            ↓
       Detail        Detail       Detail
       Item 1        Item 2       Item 3
       ₹10,000       ₹20,000      ₹30,000
          └────────────┼────────────┘
                       ↓
                 ROLL-UP SUMMARY
                       ↓
                  SUM = ₹60,000
                       ↓
               Total Order Amount
```

And then:

```text id="2k3p4q"
Total Order Amount
        │
        ↓
Field-Level Security
        │
   ┌────┴────┐
   ↓         ↓
 Manager   Sales Rep
   ✓          ✗
```

---

# 🎯 Trailhead Checklist

If Trailhead asks you to create a Roll-Up Summary Field, think:

1. **Do I have a Master-Detail relationship?**
2. **Which object is the Master?**
3. **Go to the Master object.**
4. **Fields & Relationships → New**
5. **Select Roll-Up Summary**
6. **Choose the Detail object**
7. **Choose calculation: COUNT / SUM / MIN / MAX / AVG**
8. **Choose the field if required**
9. **Add filter criteria if needed**
10. **Set field-level security**
11. **Add to page layouts**
12. **Save**

### 🧠 One-line takeaway

> **A Roll-Up Summary Field lives on the Master record and automatically summarizes information from its related Detail records, such as counting them or calculating their sum, minimum, maximum, or average. Field-level security controls who can see that calculated field.**

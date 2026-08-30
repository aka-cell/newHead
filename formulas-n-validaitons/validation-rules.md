
This unit is about **Validation Rules**. The simplest way to understand them is:

> **A Validation Rule is Salesforce's way of saying, "Before I save this record, check whether the data follows the rules. If not, stop the save and yell at the user."**

This is extremely useful for keeping bad or incomplete data out of your Salesforce org.

---

# 1. 🧠 What Is a Validation Rule?

A **validation rule** checks data when a user tries to create or update a record.

If the rule's formula evaluates to **TRUE**, Salesforce **rejects the save** and displays an error message.

Think of it like a security guard:

```text id="6u8q2m"
User enters data
       ↓
Clicks Save
       ↓
Validation Rule checks it
       ↓
   ┌───┴────┐
   ↓        ↓
Valid     Invalid
   ↓        ↓
 Save     STOP ❌
          Error
```

### Very important:

> **TRUE = validation failed → don't save**

That's slightly counterintuitive.

You might think TRUE means "everything is good."

But in a validation rule:

> **TRUE means the user has violated the rule.**

---

# 2. 🎯 Why Do We Use Validation Rules?

The main purpose is:

> **Prevent incorrect, incomplete, or inappropriate data from entering Salesforce.**

For example, suppose your company says:

> Every Opportunity must have an Amount before it can be marked Closed Won.

Without a validation rule:

```text
Opportunity
Stage: Closed Won
Amount: [empty]
```

Salesforce might happily save it.

Now your reports are garbage.

With a validation rule:

```text
Stage = Closed Won
AND
Amount is blank
        ↓
TRUE
        ↓
❌ Don't save
```

Salesforce forces the user to fix it.

---

# 3. 🎯 Use Case #1: Required Information

One common use case is making a field required **only under certain conditions**.

Suppose your company says:

> If an Opportunity is Closed Lost, the salesperson must provide a Loss Reason.

You could have:

```text id="k2r6p8"
Stage = Closed Lost
        +
Loss Reason = Blank
        ↓
❌ Error
```

Why?

Because knowing **why** a deal was lost is useful for analyzing sales performance.

For example:

```text id="n8v4t3"
Lost Opportunities

20% → Price
35% → Competitor
15% → Timing
30% → No Budget
```

That information can help management improve the sales process.

---

# 4. 🎯 Use Case #2: Prevent Invalid Data

Validation rules can also prevent logically impossible or incorrect values.

Suppose you have:

```text id="2x5m9r"
Start Date
End Date
```

You don't want:

```text
Start Date: 20 Aug
End Date: 10 Aug
```

because an event can't normally finish before it starts.

You can create a validation rule:

```text id="0j4n7s"
End Date < Start Date
```

If that's TRUE:

> ❌ Stop the save.

So:

```text id="z5q8k3"
Start: Aug 20
End: Aug 10

End < Start
    ↓
TRUE
    ↓
❌ Invalid
```

---

# 5. 🧩 Two Main Use Cases to Remember

For Trailhead, remember these:

### Use Case 1: Require information

> Make sure users provide important information when certain conditions are met.

Example:

```text id="0d6s2w"
Closed Lost
     ↓
Loss Reason required
```

### Use Case 2: Prevent invalid data

> Stop users from entering logically incorrect information.

Example:

```text id="h6r4q1"
End Date < Start Date
     ↓
❌ Invalid
```

---

# 6. 🧱 Elements of a Validation Rule

Your second objective asks you to:

> **List the elements of a validation rule.**

There are essentially **three important pieces**:

```text id="n7c5z2"
Validation Rule
      │
      ├── Formula
      ├── Error Message
      └── Error Location
```

Let's understand each.

---

## 1. Formula

The **formula** determines when the validation rule should trigger.

Example:

```text id="q1j8w6"
Amount < 0
```

If Amount is `-500`:

```text id="8x6v3z"
Amount < 0
     ↓
TRUE
     ↓
Validation error
```

If Amount is `500`:

```text id="4n2m8k"
Amount < 0
     ↓
FALSE
     ↓
Save allowed
```

Remember:

> **TRUE = block the save**

---

## 2. Error Message

This is the message the user sees when the rule is triggered.

For example:

> **Amount cannot be negative.**

Good error messages tell the user **what's wrong and ideally what they need to do**.

Bad:

> Error.

Thanks, Salesforce. Extremely informative.

Better:

> **Amount must be greater than or equal to ₹0.**

---

## 3. Error Location

You can tell Salesforce where to display the error.

Depending on the setup, you can associate it with:

* A specific field
* The top of the page

For example, if the problem is with the `Amount` field:

```text id="8h5f2p"
Amount: -₹500
        ↑
"Amount cannot be negative."
```

This makes it obvious what needs fixing.

---

# 7. 🛠️ How to Create a Validation Rule

Let's build a simple one.

### Requirement

> **Opportunity Amount cannot be negative.**

We'll create:

```text id="w4z2q9"
Amount < 0
```

---

## Step 1: Open Object Manager

Go to:

**Setup → Object Manager**

---

## Step 2: Choose the Object

Open:

**Opportunity**

Because our rule applies to Opportunities.

---

## Step 3: Open Validation Rules

Go to:

**Validation Rules**

---

## Step 4: Click New

Click:

**New**

You'll get the validation rule editor.

---

# 8. ✍️ Give the Rule a Name

For example:

```text id="v9h2p1"
Rule Name:
Amount_Cannot_Be_Negative
```

The name is mainly for administrators to identify the rule.

---

# 9. 🧮 Write the Formula

Enter:

```text id="m8r3x5"
Amount < 0
```

Meaning:

> If Amount is less than zero, trigger the validation error.

Remember the weird but crucial logic:

```text id="k6s9j2"
Amount = -500

-500 < 0
     ↓
TRUE
     ↓
❌ Error
```

But:

```text id="f3q7w1"
Amount = 500

500 < 0
    ↓
FALSE
    ↓
✓ Save
```

---

# 10. 📝 Add the Error Message

For example:

> **Amount cannot be negative.**

This tells the user exactly what needs fixing.

---

# 11. 📍 Choose the Error Location

You can display the error at:

**Field → Amount**

That makes sense because the problem is specifically with the Amount field.

---

# 12. 💾 Save

Click:

**Save**

Your validation rule is now active.

---

# 13. 🧪 Test the Validation Rule

Create or edit an Opportunity.

Enter:

```text id="8k6s4w"
Amount: -500
```

Click:

**Save**

Salesforce evaluates:

```text id="j5n7q2"
Amount < 0
   ↓
TRUE
   ↓
❌ Validation Rule triggered
```

You should see:

> Amount cannot be negative.

Change the Amount:

```text id="3q4w8h"
Amount: 500
```

Click Save.

Now:

```text id="x6f3m1"
500 < 0
   ↓
FALSE
   ↓
✓ Record saves
```

---

# 14. 🌍 More Real-World Examples

Let's look at some practical validation rules.

## Example 1: End Date Can't Be Before Start Date

Fields:

```text
Start Date
End Date
```

Formula:

```text id="c8j2v6"
End_Date__c < Start_Date__c
```

Meaning:

> If End Date is earlier than Start Date, reject the record.

Error:

> **End Date cannot be earlier than Start Date.**

---

# 15. Example 2: Closed Lost Requires a Reason

Suppose Opportunity has:

* Stage
* Loss Reason

Requirement:

> If Stage is Closed Lost, Loss Reason must be filled in.

Conceptually:

```text id="r4t9m2"
Stage = "Closed Lost"
AND
Loss Reason is blank
```

Formula:

```text id="x2k6p7"
AND(
    ISPICKVAL(StageName, "Closed Lost"),
    ISBLANK(Loss_Reason__c)
)
```

If both conditions are true:

```text id="e8q3y1"
Closed Lost
    +
No Loss Reason
    ↓
TRUE
    ↓
❌ Error
```

Error:

> **Please provide a Loss Reason before marking the Opportunity Closed Lost.**

This is a very realistic Salesforce use case.

---

# 16. Example 3: Discount Can't Exceed 50%

Suppose:

```text id="h4y7v9"
Discount = 70%
```

You don't want salespeople giving absurd discounts.

Formula:

```text id="q8m5k2"
Discount__c > 0.50
```

If true:

> ❌ Error.

Message:

> **Discount cannot exceed 50%.**

---

# 17. 🧠 Understanding AND()

You'll see functions like `AND()` in validation rules.

`AND()` means:

> **All conditions must be TRUE.**

Example:

```text id="z3p9s4"
AND(
    Stage = Closed Lost,
    Loss Reason = blank
)
```

Think:

```text id="k6f2w8"
Condition 1 ✓
Condition 2 ✓
       ↓
AND = TRUE
       ↓
❌ Validation error
```

But:

```text id="y8v4m3"
Condition 1 ✓
Condition 2 ✗
       ↓
AND = FALSE
       ↓
✓ Save
```

---

# 18. 🧠 Understanding OR()

`OR()` means:

> **At least one condition must be TRUE.**

For example, perhaps you don't want an Account to have both a blank phone **and** blank email.

Conceptually:

```text id="x5g1q9"
OR(
    Phone is blank,
    Email is blank
)
```

If either is blank, the rule triggers.

Be careful though: whether this is the business requirement you actually want matters. Validation rules are logic, not mind readers.

---

# 19. 🧰 Useful Functions

You'll encounter these frequently:

### ISBLANK()

Checks whether a field is blank.

```text id="2h8x5m"
ISBLANK(Email)
```

Means:

> Is Email empty?

---

### ISPICKVAL()

Checks the value of a Picklist.

```text id="7q4m8s"
ISPICKVAL(StageName, "Closed Won")
```

Means:

> Is Stage equal to Closed Won?

---

### AND()

All conditions must be true.

```text id="n2j6x4"
AND(condition1, condition2)
```

---

### OR()

At least one condition must be true.

```text id="m9f3w7"
OR(condition1, condition2)
```

---

# 20. ⚠️ The Most Important Validation Rule Concept

This deserves repetition because it's the thing most likely to trip you up:

### Validation Rule:

```text
Formula = TRUE
```

means:

> **The data is invalid → block save.**

Not:

> "Everything is valid."

Example:

```text id="b7k4s1"
Amount < 0
```

If Amount = `-100`:

```text
-100 < 0
   ↓
TRUE
   ↓
❌ BLOCK SAVE
```

If Amount = `100`:

```text
100 < 0
   ↓
FALSE
   ↓
✓ ALLOW SAVE
```

---

# 21. 🆚 Validation Rule vs Formula Field

These can look similar because both use formulas, but they do completely different jobs.

### Formula Field

**Calculates something.**

```text id="n4m7c2"
Quantity × Price
       ↓
Total
```

It produces a value.

---

### Validation Rule

**Checks whether something is allowed.**

```text id="f8q1x5"
Amount < 0
   ↓
TRUE
   ↓
❌ Don't save
```

It prevents bad data.

### Easy memory trick:

> **Formula Field = Calculate**

> **Validation Rule = Prevent**

---

# 🎯 Trailhead Checklist

If Trailhead asks you to create a validation rule:

1. **Setup**
2. **Object Manager**
3. Select the object
4. **Validation Rules**
5. **New**
6. Give the rule a name
7. Write the validation formula
8. Add a clear error message
9. Choose where the error should appear
10. **Save**
11. Test both:

* Invalid data → should be rejected
* Valid data → should save

---

# 🧠 Final Cheat Sheet

### Validation Rule

> Checks data before Salesforce saves a record and blocks the save when the rule evaluates to TRUE.

### Three key elements

```text id="u7k3q9"
Validation Rule
      │
      ├── Formula
      │     ↓
      │   When should it fail?
      │
      ├── Error Message
      │     ↓
      │   What should the user see?
      │
      └── Error Location
            ↓
          Where should the error appear?
```

### Common use cases

**Require information:**

```text
Closed Lost
+
Loss Reason blank
↓
❌
```

**Prevent invalid data:**

```text
End Date < Start Date
↓
❌
```

### Golden rule

> **Validation formula TRUE = bad data = Salesforce blocks the save.**

### One-line takeaway

> **Validation Rules protect data quality by checking a condition before a record is saved. If the formula evaluates to TRUE, Salesforce stops the save and shows the user an error explaining what needs to be fixed.**

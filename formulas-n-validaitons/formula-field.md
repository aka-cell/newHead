
This unit introduces **Formula Fields**, one of the more useful Salesforce features because they let Salesforce **calculate a value automatically instead of making users type or manually calculate it**.

Think of a formula field as:

> **“Salesforce, take these existing values, do some calculation, and show me the result.”**

For example:

```text id="5f2d8m"
Quantity × Price = Total Price
```

Nobody has to manually calculate the total. Salesforce does the boring arithmetic. Humanity survives another day.

---

# 1. 🧠 What is a Formula Field?

A **formula field** is a field whose value is **calculated automatically using a formula**.

Unlike a normal field, users don't normally enter the value directly.

### Normal field

You might have:

```text id="j5q8yn"
Quantity: 5
Price: ₹2,000
Total: ______
```

Someone would have to calculate:

> 5 × ₹2,000 = ₹10,000

With a formula field:

```text id="w8j9xk"
Quantity: 5
Price: ₹2,000

Total: ₹10,000
```

Salesforce calculates the Total automatically.

---

# 2. 🎯 Why Are Formula Fields Useful?

The main advantage is **automation and consistency**.

Suppose 100 salespeople calculate something manually.

One person might calculate:

> ₹50,000 × 10% = ₹5,000

Another might accidentally calculate:

> ₹50,000 × 15% = ₹7,500

Now your database has incorrect information because humans were allowed near arithmetic.

A formula gives Salesforce a consistent calculation.

### Formula:

```text id="m4b9kw"
Amount × 0.10
```

Every record uses the same logic.

---

# 3. 🧩 How Formula Fields Work

A formula field uses information that already exists on the record.

For example:

```text id="p1j6xc"
Quantity = 10
Price = ₹500

Formula:
Quantity * Price

Result:
₹5,000
```

The important thing is:

> **The formula doesn't usually store a manually entered answer. It calculates the answer from other fields.**

If Quantity changes:

```text id="x5z5fw"
Quantity: 10
Price: ₹500
Total: ₹5,000
```

Then Quantity becomes 20:

```text id="h3v4jb"
Quantity: 20
Price: ₹500
Total: ₹10,000
```

The formula recalculates automatically.

---

# 4. 🌍 Real-World Use Cases

There are tons of uses.

## Use Case 1: Calculate Total Price

You have:

```text id="q4m4l8"
Quantity = 5
Unit Price = ₹1,000
```

Formula:

```text id="6r3wcz"
Quantity * Unit_Price
```

Result:

> ₹5,000

---

## Use Case 2: Calculate Discount

Suppose:

```text id="6d7qk3"
Amount = ₹50,000
Discount = 10%
```

Formula:

```text id="1p0r8w"
Amount * Discount
```

Result:

> ₹5,000

---

## Use Case 3: Calculate Age

Suppose you have:

```text id="w3s4fn"
Birthdate
```

A formula can calculate the person's age based on the current date.

This means you don't have to manually update:

> Age = 20

when they turn 21.

The formula calculates it dynamically.

---

## Use Case 4: Calculate Profit

Suppose:

```text id="0s1b3e"
Sale Price = ₹100,000
Cost = ₹70,000
```

Formula:

```text id="c1w9x6"
Sale Price - Cost
```

Result:

> ₹30,000

---

# 5. 🛠️ How to Create a Formula Field

Let's create a simple example.

Suppose you have a custom object called:

> Product Order

It has:

* Quantity
* Unit Price

You want:

> Total Price

### Step 1

Go to:

**Setup → Object Manager**

### Step 2

Open your object.

For example:

**Product Order**

### Step 3

Go to:

**Fields & Relationships**

### Step 4

Click:

**New**

### Step 5

Select:

**Formula**

Then click **Next**.

---

# 6. 📝 Choose the Formula Return Type

Salesforce asks:

> What kind of value will this formula produce?

For example:

```text id="f0e1km"
Formula:
Quantity × Unit Price

Result:
₹10,000
```

The result is money, so choose:

**Currency**

Other possible return types include things like:

* Number
* Percent
* Text
* Date
* Date/Time
* Checkbox

### Important

The return type needs to match the kind of value your formula produces.

For example:

```text id="z0l9x2"
5 + 10
```

→ Number

Whereas:

```text id="v3j8as"
FirstName + " " + LastName
```

→ Text

---

# 7. 🧮 Use the Formula Editor

This is another major objective.

After selecting the formula field, Salesforce gives you a **Formula Editor**.

You'll use it to build your formula.

For example:

```text id="7q0j4x"
Quantity * Unit_Price
```

The editor helps you:

* Insert fields
* Insert operators
* Use functions
* Check syntax

You don't necessarily need to memorize every Salesforce field/API name because the editor can help you insert fields.

---

# 8. 🧰 Formula Editor: The Important Parts

The Formula Editor provides tools for constructing your formula.

You'll commonly work with:

### Fields

Existing fields from the record.

Example:

```text id="b6c1q4"
Quantity
Unit Price
Amount
Discount
```

---

### Operators

These perform calculations or comparisons.

Common ones:

```text id="p7x6v2"
+    Addition
-    Subtraction
*    Multiplication
/    Division
```

Examples:

```text id="5k5w4b"
Amount + Tax

Amount - Discount

Quantity * Price

Revenue / Number_of_Customers
```

---

### Functions

Functions perform specific operations.

Examples include:

```text id="t4h3c7"
TODAY()
IF()
AND()
OR()
ROUND()
ISBLANK()
```

You'll learn these more deeply as formulas become more advanced.

---

# 9. 🧪 Create a Simple Formula

Let's create:

> Total Price = Quantity × Unit Price

Suppose the fields are:

```text id="z2j7e4"
Quantity
Unit Price
```

### Formula

```text id="h0t8qx"
Quantity * Unit_Price
```

In Salesforce, you can use the Formula Editor to select the fields rather than manually guessing their exact names.

---

# 10. 🔢 Simple Formula Examples

These are the kinds of formulas you should understand at this stage.

### Addition

```text id="w8p2av"
Amount + Tax
```

Meaning:

> Add Amount and Tax.

---

### Subtraction

```text id="q3j9ex"
Amount - Discount
```

Meaning:

> Subtract Discount from Amount.

---

### Multiplication

```text id="3v7k3b"
Quantity * Price
```

Meaning:

> Quantity multiplied by Price.

---

### Division

```text id="0v1q0z"
Total_Sales / Number_of_Orders
```

Meaning:

> Average sales per order.

---

# 11. 🧠 Using IF()

You may also encounter simple conditional formulas.

`IF()` basically means:

> **If this condition is true, show A. Otherwise, show B.**

Imagine an Opportunity has:

```text id="x8q3qj"
Amount = ₹100,000
```

You want to label large deals.

Conceptually:

```text id="b4h2me"
IF(
    Amount > 50000,
    "Large Deal",
    "Small Deal"
)
```

Result:

```text id="z7j0pu"
Amount = ₹100,000

Result = Large Deal
```

If Amount were ₹20,000:

```text id="l9j6g4"
Result = Small Deal
```

So:

```text id="x6k0pv"
IF(condition, value_if_true, value_if_false)
```

That's an extremely useful pattern.

---

# 12. 🌍 Real-World Salesforce Example

Imagine you're a sales manager.

Your Opportunity contains:

```text id="0v1z7a"
Opportunity Amount: ₹800,000
Discount: ₹80,000
```

You create a formula:

```text id="8q2k3z"
Amount - Discount
```

Salesforce automatically shows:

> **Net Amount = ₹720,000**

Now someone changes the discount to ₹100,000.

The formula automatically becomes:

> **Net Amount = ₹700,000**

Nobody needs to remember to update another field.

That's the power of formulas.

---

# 13. ⚠️ Formula Field vs Normal Field

This distinction is important.

### Normal field

User enters the value:

```text id="z4z1qk"
Discount:
₹80,000
```

### Formula field

Salesforce calculates it:

```text id="x0c1hs"
Amount: ₹800,000
Discount: ₹80,000

Net Amount:
₹720,000
```

The user doesn't manually type `₹720,000`.

Salesforce calculates it.

---

# 14. ⚠️ Formula Fields Are Dynamic

Suppose:

```text id="7c3e5j"
Amount = ₹100,000
Discount = ₹10,000

Net Amount = ₹90,000
```

Then:

```text id="1y3j1a"
Discount = ₹20,000
```

Salesforce recalculates:

```text id="3n2n8q"
Net Amount = ₹80,000
```

You don't need an automation just to keep the calculated value synchronized.

That's one reason formula fields are so useful.

---

# 15. 🧠 Formula Field vs Automation

You may eventually learn about **Flow**, which can also calculate or update values.

The basic distinction is:

### Formula Field

> **Calculate something when you need to see it.**

Example:

```text id="v6g0r1"
Net Amount = Amount - Discount
```

### Automation

> **Perform an action or change stored data because something happened.**

Example:

```text id="5y2x2s"
Opportunity becomes Closed Won
        ↓
Create a follow-up task
```

So don't reach for automation when all you need is a calculated value.

---

# 16. 🎯 How to Think About Formula Fields

When you see a requirement like:

> "Automatically calculate the total price from quantity and unit price."

Your brain should immediately go:

```text id="h6k8i5"
Existing fields?
      ↓
Quantity
Unit Price
      ↓
Need calculation?
      ↓
YES
      ↓
Formula Field
```

Then:

```text id="4u8d3m"
Formula:
Quantity × Unit Price
```

Done.

---

# 🧠 Final Cheat Sheet

### Formula Field

> A field that automatically calculates its value from other data.

### Formula Editor

> The tool Salesforce provides to build and validate formulas.

### Common operators

```text id="z6m9m0"
+  Add
-  Subtract
*  Multiply
/  Divide
```

### Common functions you'll encounter

```text id="9h8f0k"
IF()
TODAY()
AND()
OR()
ROUND()
ISBLANK()
```

### Typical use cases

```text id="4b4z9a"
Quantity × Price
        ↓
Total

Amount - Discount
        ↓
Net Amount

Revenue - Cost
        ↓
Profit

Condition
        ↓
IF()
        ↓
Status/Label
```

### 🧠 One-line takeaway

> **A Formula Field lets Salesforce calculate a value automatically from existing fields, keeping calculations consistent and up to date without users having to manually enter the result.**

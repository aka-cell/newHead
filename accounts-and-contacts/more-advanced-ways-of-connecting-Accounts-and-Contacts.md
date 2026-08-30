
This unit is about **more advanced ways of connecting Accounts and Contacts**. The basic idea is simple: in real businesses, relationships are messy. A person can work with multiple companies, companies can belong to larger companies, and multiple employees can work together on one customer. Salesforce has features for all three situations.

# 1. 🔗 Different Types of Account & Contact Relationships

Let's start with the basic relationship.

### Account → Contact

A **Contact** is usually a person associated with an **Account**.

Example:

```text
ABC Technologies
      │
      ├── Rahul Sharma
      ├── Priya Patel
      └── Arjun Mehta
```

Here:

* **ABC Technologies** = Account
* **Rahul, Priya, Arjun** = Contacts

But real businesses get more complicated.

A person might work with multiple companies, and one company might own another company.

That's where the next features come in.

---

# 2. 👤 One Contact → Multiple Accounts

Normally, you might think:

> One Contact belongs to one Account.

But Salesforce can support a situation where **one Contact is related to multiple Accounts**.

This is called **Contacts to Multiple Accounts**.

### Real-world example

Suppose Rahul is an independent consultant.

He works with:

```text
Rahul Sharma
     │
     ├──── ABC Technologies
     │
     └──── XYZ Solutions
```

Rahul is one person, but he's associated with **two companies**.

Instead of creating:

```text
Rahul → ABC
Rahul → XYZ
```

as two completely separate Contact records, Salesforce can let you use **one Contact** and associate that Contact with multiple Accounts.

---

# 3. 🧠 Why is this useful?

Consider a consultant, lawyer, board member, or contractor.

For example:

> Sarah is a consultant who works with both Microsoft and Amazon.

You want:

```text
Sarah
 │
 ├── Microsoft
 └── Amazon
```

Now if Sarah's email or phone number changes, you don't have to update two separate Contact records.

You maintain **one Contact**.

This keeps your data cleaner and avoids duplicate people.

---

# 4. 🛠️ How to Relate One Contact to Multiple Accounts

First, Salesforce needs the **Contacts to Multiple Accounts** feature enabled in the relevant org.

Once enabled, you can associate additional Accounts with a Contact.

### Step 1

Go to the **Contacts** tab.

### Step 2

Open the Contact.

For example:

> Rahul Sharma

### Step 3

Find the **Related Accounts** section.

You might have:

```text
Related Accounts

ABC Technologies
```

### Step 4

Click:

**Add Account**

### Step 5

Search for the additional Account.

For example:

> XYZ Solutions

### Step 6

Save the relationship.

Now:

```text id="9hlr9k"
Rahul Sharma
     │
     ├── ABC Technologies
     └── XYZ Solutions
```

The Contact can now be related to both Accounts.

---

# 5. 🏢 Account Hierarchy

Now let's move from **people → companies** to **company → company**.

An **Account Hierarchy** lets you show relationships between related Accounts.

For example, imagine:

```text
Tata Group
    │
    ├── Tata Motors
    ├── Tata Steel
    └── Tata Consumer Products
```

The parent company is:

> Tata Group

The other Accounts are subsidiaries or related companies.

Salesforce can represent this as an **Account Hierarchy**.

---

# 6. 🧠 Why Use Account Hierarchies?

Large businesses often have:

* Parent companies
* Subsidiaries
* Divisions
* Regional organizations

Suppose your company sells software to:

```text
Global Corp
    │
    ├── Global Corp India
    ├── Global Corp UK
    └── Global Corp USA
```

Without a hierarchy, these Accounts may look like completely unrelated customers.

With an Account Hierarchy:

```text
             Global Corp
                  │
        ┌─────────┼─────────┐
        ↓         ↓         ↓
      India       UK        USA
```

Your sales team can understand the **corporate structure**.

---

# 7. 🛠️ How to Create an Account Hierarchy

The hierarchy is generally created by specifying the **Parent Account** on an Account.

### Step 1

Go to:

**Accounts**

### Step 2

Open the child Account.

For example:

> Global Corp India

### Step 3

Click **Edit**.

### Step 4

Find the:

**Parent Account**

field.

### Step 5

Select:

> Global Corp

### Step 6

Click:

**Save**

Now Salesforce knows:

```text
Global Corp
     │
     └── Global Corp India
```

Repeat the process for other subsidiaries.

You can then view the hierarchy from the Account.

---

# 8. 👥 What is an Account Team?

Now imagine you're dealing with a major customer:

> Microsoft

One salesperson isn't handling everything.

Maybe:

```text
Rahul → Account Executive
Priya → Sales Engineer
Arjun → Customer Success Manager
Neha → Support Specialist
```

They're all working with the same Account.

An **Account Team** lets you formally associate multiple Salesforce users with an Account and specify their roles.

Think:

> **Account Team = the Salesforce users responsible for working with a particular customer.**

---

# 9. 🌍 Real-World Example

Suppose your company has a huge customer:

> ABC Corporation

The customer is important enough that several employees work with them.

You could have:

```text
              ABC Corporation
                    │
       ┌────────────┼────────────┐
       ↓            ↓            ↓
    Rahul         Priya         Arjun
 Account Exec   Sales Engineer  Support
```

The Account Team makes these responsibilities visible inside Salesforce.

---

# 10. 🛠️ How to Set Up an Account Team

### Step 1

Open the Account.

For example:

> ABC Corporation

### Step 2

Find the:

**Account Team** related list.

Depending on your Salesforce configuration, you may need to add/display this related list on the Account page layout.

### Step 3

Click:

**Add Account Team Members**

### Step 4

Select a Salesforce user.

For example:

> Rahul Sharma

### Step 5

Choose the person's **Account Team Role**.

For example:

> Account Executive

### Step 6

Configure the appropriate access levels if your org provides those options.

For example:

* Account access
* Contact access
* Opportunity access
* Case access

### Step 7

Add the next team member.

For example:

```text
Rahul → Account Executive
Priya → Sales Engineer
Arjun → Customer Support
```

### Step 8

Save.

Now Salesforce knows who is working on that Account and what role each person has.

---

# 11. 🧩 Don't Confuse Contact With Account Team Member

This is **very important**.

Suppose:

```text
ABC Corporation
```

has:

### Contacts

People **who work for ABC Corporation**:

```text
Rahul → IT Manager
Priya → CFO
```

### Account Team Members

People **from YOUR company who work on the ABC Corporation account**:

```text
Arjun → Account Executive
Neha → Support
```

So:

```text
                    ABC Corporation
                         │
             ┌───────────┴───────────┐
             ↓                       ↓
         CONTACTS               ACCOUNT TEAM
      Customer's people          Your people
             │                       │
       Rahul, Priya             Arjun, Neha
```

This distinction is easy to mix up.

**Contacts = customer's people**

**Account Team = your company's Salesforce users**

---

# 12. 🧠 Put Everything Together

Imagine you're managing **Global Corp**.

It has subsidiaries:

```text
                Global Corp
                     │
          ┌──────────┼──────────┐
          ↓          ↓          ↓
       India         UK        USA
```

The India Account has several Contacts:

```text
Global Corp India
       │
       ├── Rahul
       ├── Priya
       └── Arjun
```

Rahul is also an external consultant working with another company:

```text
                Rahul
               /     \
              ↓       ↓
       Global Corp   XYZ Ltd
```

And your own company has an Account Team working on Global Corp:

```text
Global Corp
     │
     └── Account Team
           ├── Sarah → Account Executive
           ├── David → Sales Engineer
           └── Emma → Support
```

Now Salesforce can represent a surprisingly realistic business structure.

---

# 🧠 The 3 Concepts You Need to Remember

### 1. Contacts to Multiple Accounts

> **One person can be associated with multiple companies.**

```text
Rahul
 ├── Company A
 └── Company B
```

Useful for consultants, contractors, board members, etc.

---

### 2. Account Hierarchy

> **Shows parent-child relationships between companies.**

```text
Parent Company
    ├── Subsidiary A
    ├── Subsidiary B
    └── Subsidiary C
```

Useful for corporate groups and subsidiaries.

---

### 3. Account Team

> **Shows the Salesforce users from your organization who work on an Account.**

```text
Customer Account
      │
      └── Your Account Team
             ├── Sales
             ├── Engineering
             └── Support
```

---

# 🎯 The Easiest Way to Remember the Whole Unit

Think about **who is connected to whom**:

```text
                 ACCOUNT
                    │
          ┌─────────┴─────────┐
          ↓                   ↓
      CONTACTS            ACCOUNT TEAM
   Customer's people      Your employees
          │
          ↓
   Can relate to
   multiple Accounts


ACCOUNT
   │
   ↓
PARENT ACCOUNT
   │
   ├── Child Account
   ├── Child Account
   └── Child Account
```

### Final takeaway

> **Contacts represent people connected to customers. Contacts to Multiple Accounts lets one person connect to several companies. Account Hierarchies show how companies are related to each other. Account Teams show which of your Salesforce users are working on a customer and what their roles are.**


This unit is about **Salesforce Users**. Don't confuse a *user* with a *Contact*. A Contact is generally a person your company deals with. A User is a person who has **access to your Salesforce org**.

That distinction matters a lot.

# 1. 👤 What is a Salesforce User?

A **Salesforce User** is someone who has a login and can access Salesforce.

For example, your company might have:

```text id="k8e0u3"
Salesforce Organization
        │
 ┌──────┼─────────┐
 ↓      ↓         ↓
Sales    Support   Manager
User     User      User
```

Each person gets their own Salesforce **user account**.

### Simple definition

> **User = someone who can log in to and use your Salesforce organization.**

---

# 2. 🧠 User vs Contact

This is one of those things that looks obvious until Salesforce makes it confusing.

### Contact

A Contact is usually **someone your company interacts with**.

Example:

> Rahul works at ABC Corporation, your customer.

```text id="ih8w4m"
ABC Corporation
      │
      └── Rahul
          Contact
```

Rahul doesn't necessarily have access to your Salesforce.

### User

A User is **someone inside your organization who needs Salesforce access**.

Example:

> Sarah is your company's sales representative.

```text id="h8et9q"
Your Company
      │
      └── Sarah
          Salesforce User
```

Sarah can log in and work with Salesforce.

### Remember:

> **Contact = person you're dealing with**

> **User = person using Salesforce**

A person can technically be both, but they serve different purposes.

---

# 3. 📋 What Information Does a User Account Contain?

A Salesforce User record contains information Salesforce needs to identify the person and control their access.

Important fields include:

### First Name / Last Name

The user's name.

```text id="5g2q81"
First Name: Sarah
Last Name: Sharma
```

---

### Username

This is the user's **unique Salesforce login name**.

It looks like an email address, for example:

```text id="4w3j6x"
sarah@company.com
```

But here's an important detail:

> A Salesforce username must be **globally unique across all Salesforce organizations**.

So even if your actual email is `sarah@company.com`, Salesforce may require a different unique username, such as:

```text id="j8h8gy"
sarah@company.salesforce
```

The username is what Salesforce uses for login.

---

### Email

The user's actual email address.

Salesforce uses it for things such as:

* Notifications
* Password reset
* System communications

---

### Profile

The **Profile** determines the user's basic permissions and what they can do in Salesforce.

For example:

```text id="8r5g3b"
Sales User
   ↓
Can access sales-related features
```

Think:

> **Profile = baseline permissions**

---

### Role

A **Role** helps determine the user's position in the organization's hierarchy and can affect record visibility.

For example:

```text id="3f0h4p"
Sales Manager
     │
     ├── Sales Rep
     ├── Sales Rep
     └── Sales Rep
```

Think:

> **Role = where the user sits in the organization's hierarchy**

Don't confuse it with Profile.

---

### User License

The **User License** determines what type of Salesforce access the user is entitled to.

For example, different licenses can provide access to different Salesforce functionality.

---

### Time Zone

Determines how Salesforce displays times for that user.

For example:

```text id="u5c5g7"
User A → India Standard Time
User B → Pacific Time
```

Same Salesforce organization, different local times.

---

### Language / Locale

Controls things such as:

* Language
* Date formats
* Number formats

---

# 4. 🧠 The Important User Fields

You don't need to memorize every field.

Focus on these:

| User Information | What it controls                  |
| ---------------- | --------------------------------- |
| Name             | Who the user is                   |
| Username         | How they log in                   |
| Email            | Where Salesforce contacts them    |
| Profile          | What they can basically do        |
| Role             | Where they sit in the hierarchy   |
| User License     | Type of Salesforce access         |
| Time Zone        | How times are displayed           |
| Locale           | Regional formatting               |
| Active           | Whether they can currently log in |

### Mental model

```text id="8aw4as"
USER
 │
 ├── Identity
 │     ├── Name
 │     ├── Username
 │     └── Email
 │
 ├── Access
 │     ├── Profile
 │     └── License
 │
 ├── Organization
 │     └── Role
 │
 └── Settings
       ├── Time Zone
       └── Locale
```

---

# 5. 🛠️ How to Add a Single User

Suppose your company hires a new salesperson:

> Priya Patel

You need to give her Salesforce access.

### Step 1

Go to:

**Setup**

### Step 2

In **Quick Find**, search:

**Users**

### Step 3

Select:

**Users**

You will see the list of existing Salesforce users.

### Step 4

Click:

**New User**

### Step 5

Enter the user's information.

For example:

```text id="9h5jri"
First Name: Priya
Last Name: Patel

Username: priya@company.salesforce
Email: priya@company.com

Profile: Sales User
Role: Sales Representative
```

You'll also configure things such as:

* User License
* Time Zone
* Locale
* Language

The exact available options depend on your Salesforce org and licenses.

### Step 6

Make sure:

**Active = checked**

if you want the user to be able to log in immediately.

### Step 7

Click:

**Save**

Salesforce creates the User.

Depending on the configuration, Salesforce can send the user an email with instructions for accessing the org.

---

# 6. 👥 How to Add Multiple Users

Suppose your company hires:

```text id="7q9xip"
Priya
Rahul
Arjun
Neha
```

Creating each user individually would be tedious.

Because humans apparently enjoy repetitive administrative work, Salesforce provides ways to create multiple users together.

### Step 1

Go to:

**Setup → Users**

### Step 2

Look for:

**Add Multiple Users**

### Step 3

Choose the number/type of users you're adding.

### Step 4

Enter the required information for each person.

For example:

| First Name | Last Name | Username         | Profile |
| ---------- | --------- | ---------------- | ------- |
| Priya      | Patel     | priya@company... | Sales   |
| Rahul      | Sharma    | rahul@company... | Sales   |
| Neha       | Mehta     | neha@company...  | Support |

### Step 5

Configure the common settings.

### Step 6

Save the users.

Salesforce creates the accounts in bulk.

---

# 7. ❄️ What Does "Freeze User" Mean?

This is extremely important.

**Freezing a user temporarily prevents them from logging in.**

But it **doesn't deactivate their user account**.

Think of it as:

> **Freeze = temporarily lock the door.**

The user still exists.

Their records, ownership, and other associations remain.

---

# 8. 🧊 When Would You Freeze Someone?

Imagine an employee is still technically active in Salesforce, but you temporarily need to prevent access.

For example:

```text id="2h1zv4"
Employee
   ↓
Still exists in Salesforce
   ↓
But access needs to stop temporarily
```

You can **freeze** the user.

This is useful when you need to stop login access without immediately making the user inactive.

---

# 9. 🛠️ How to Freeze a User

### Step 1

Go to:

**Setup → Users**

### Step 2

Find the user.

For example:

> Priya Patel

### Step 3

Open the user.

### Step 4

Click:

**Freeze**

Salesforce prevents the user from logging in.

The user remains in Salesforce.

---

# 10. 🚫 What Does "Deactivate User" Mean?

**Deactivating a user makes their Salesforce user account inactive.**

An inactive user can't log in.

So both freezing and deactivating prevent normal login access, but they are used differently.

### Freeze

Temporary access block:

```text id="k7sn1b"
User exists
     ↓
Frozen
     ↓
Cannot log in
     ↓
Can be unfrozen later
```

### Deactivate

User is made inactive:

```text id="2knq1p"
User
 ↓
Inactive
 ↓
Cannot log in
```

---

# 11. 🛠️ How to Deactivate a User

### Step 1

Go to:

**Setup → Users**

### Step 2

Find the user.

### Step 3

Click:

**Edit**

### Step 4

Uncheck:

**Active**

### Step 5

Save.

The user is now inactive.

---

# 12. ⚠️ Why Don't We Just Delete Users?

This is a very important Salesforce concept.

Salesforce generally **doesn't let you simply delete a user** because that user may be connected to lots of business data.

Imagine Sarah owns:

```text id="3fzx2c"
Sarah
 │
 ├── 50 Accounts
 ├── 20 Opportunities
 ├── 100 Tasks
 └── 15 Cases
```

If you deleted Sarah entirely, Salesforce would have a massive data-management problem.

Instead, you **deactivate** the user.

The historical records remain.

```text id="r36xep"
Sarah
  ↓
Inactive User

Old records
  ↓
Still exist
```

This preserves the organization's history.

---

# 13. 🔄 What Happens After Deactivation?

Suppose Sarah leaves the company.

Before:

```text id="u4v6u3"
Sarah
Active
   ↓
Can log in
   ↓
Owns records
```

After deactivation:

```text id="0m2t3h"
Sarah
Inactive
   ↓
Cannot log in
   ↓
Historical Salesforce data remains
```

However, depending on the organization's needs, administrators may need to **transfer ownership of records** to another active user.

For example:

```text id="o6e1g3"
Sarah
  │
  ├── Account A
  ├── Account B
  └── Opportunity C
          ↓
Transfer ownership
          ↓
David
```

This is why deactivating users should be treated as an administrative/data-management process, not merely flipping a checkbox and walking away.

---

# 14. 🆚 Freeze vs Deactivate

This is probably the most important comparison in this unit.

| Freeze                                  | Deactivate                                           |
| --------------------------------------- | ---------------------------------------------------- |
| Temporarily blocks login                | Makes user inactive                                  |
| User remains active                     | User becomes inactive                                |
| Can be unfrozen                         | Can be reactivated                                   |
| Useful for temporary access restriction | Common when someone leaves or no longer needs access |
| User record remains                     | User record remains                                  |

### Easy memory trick

> 🧊 **Freeze = pause access**

> 🚫 **Deactivate = turn the user off**

Neither one means:

> "Delete all their Salesforce history."

---

# 15. 🌍 Real-World Scenario

Imagine a company has three employees:

```text id="yub4y5"
Sarah → Sales Manager
Rahul → Sales Rep
Priya → Support
```

### Sarah temporarily needs access blocked

Maybe there's a temporary security issue.

You could:

> **Freeze Sarah**

```text
Sarah
 ↓
Frozen
 ↓
Cannot log in
```

Her user account still exists.

---

### Rahul leaves the company

You would generally:

> **Deactivate Rahul**

```text
Rahul
 ↓
Inactive
 ↓
Cannot log in
```

His historical records remain in Salesforce, and any records that need a new owner can be reassigned.

---

# 🧠 The Mental Model

Think of Salesforce Users as employees with **keys to the Salesforce building**.

```text
USER
 │
 ├── Identity
 │    ├── Name
 │    ├── Username
 │    └── Email
 │
 ├── Access
 │    ├── License
 │    └── Profile
 │
 ├── Hierarchy
 │    └── Role
 │
 └── Status
      ├── Active
      ├── Frozen
      └── Inactive
```

And remember:

```text id="5r2s2j"
FREEZE
  ↓
"Keep the account, temporarily block login."

DEACTIVATE
  ↓
"Make the account inactive so they can't log in."
```

### 🎯 One-line takeaway

> **A Salesforce User is someone who can access your Salesforce org. User information controls their identity, permissions, role, and settings. Add users through Setup → Users, freeze them when you need a temporary login block, and deactivate them when they should no longer have Salesforce access.**

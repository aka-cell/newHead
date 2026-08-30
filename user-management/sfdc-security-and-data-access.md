
This unit is about **Salesforce security and data access**.

The big question is:

> **“Who is allowed to see or change which data?”**

Imagine a Salesforce org with 500 employees. You probably don't want the intern in marketing casually editing a CEO's sales opportunities. Salesforce gives administrators several layers of security to prevent exactly that particular flavor of corporate disaster.

---

# 1. 🧠 How Salesforce Controls Data Access

Salesforce controls access at **multiple levels**.

The most important levels to understand are:

```text
                    Salesforce Security
                           │
        ┌──────────────────┼──────────────────┐
        ↓                  ↓                  ↓
 Organization          Objects             Fields
   Access              Access              Access
        │                  │                  │
        └──────────────────┼──────────────────┘
                           ↓
                        Records
                     Who sees what?
```

Let's break them down.

---

# 2. 🏢 Organization-Level Access

This controls **whether a person can access Salesforce at all**.

This is largely handled through:

* User accounts
* User licenses
* Login settings
* Profiles/permissions

For example:

```text
Sarah → Active User → Can log in
Rahul → Inactive User → Can't log in
```

If Rahul's user account is inactive, it doesn't matter how many permissions you give him. He can't use Salesforce.

Think:

> **Organization level = Can this person enter the Salesforce building?**

---

# 3. 📦 Object-Level Access

Once someone can enter Salesforce, you need to decide:

> **Which objects can they access?**

For example:

```text
Salesperson:
✓ Accounts
✓ Contacts
✓ Opportunities
✗ Employee Payroll
```

A user might be allowed to:

* Read an object
* Create records
* Edit records
* Delete records

These are called **object permissions**.

### Example

Suppose you have a custom object:

> Vehicles

You could give a Sales User:

```text
Vehicle
✓ Read
✓ Create
✓ Edit
✗ Delete
```

They can work with Vehicle records, but they can't delete them.

---

# 4. 🏷️ Field-Level Access

Now suppose a user can access an Opportunity.

Does that mean they should see **every field**?

Not necessarily.

You might have:

```text
Opportunity

Name: Enterprise Deal
Amount: ₹50,00,000
Stage: Negotiation
Profit Margin: 17%
```

Maybe normal salespeople can see:

```text
✓ Name
✓ Amount
✓ Stage
✗ Profit Margin
```

The **Profit Margin** field could be restricted to managers.

That's **field-level security**.

Think:

> **Object security = Can you enter the room?**

> **Field security = Which information inside the room can you see?**

---

# 5. 📄 Record-Level Access

This is where things get especially important.

A user might have permission to access the **Account object**, but that doesn't automatically mean they should see **every Account record**.

For example:

```text
Account Object
│
├── Microsoft
├── Amazon
├── Tata Motors
└── ABC Corporation
```

Maybe a salesperson should only see Accounts assigned to their region.

```text
Rahul
 ↓
Can see:
├── Mumbai Accounts
└── Pune Accounts

Cannot see:
└── Delhi Accounts
```

This is **record-level security**.

And this is where **Organization-Wide Defaults, role hierarchy, sharing rules, teams, and manual sharing** become important.

---

# 6. 🧠 The Security Layers Together

Here's the easiest way to understand the whole thing:

```text
1. ORGANIZATION
   ↓
Can the user access Salesforce?

2. OBJECT
   ↓
Can they access Accounts?

3. FIELD
   ↓
Can they see the Salary field?

4. RECORD
   ↓
Can they see THIS particular Account?
```

So you can have:

```text
User
 ↓
Can enter Salesforce
 ↓
Can access Account object
 ↓
Can see most Account fields
 ↓
Can only see specific Account records
```

This layered approach is one of Salesforce's biggest strengths.

---

# 7. 🔐 Permission Sets

Now we get to the second learning objective.

A **Permission Set** gives a user **additional permissions** without changing their Profile.

This is extremely useful.

### Example

Suppose you have:

```text
Profile: Sales User
```

Most salespeople need the same basic permissions.

But one salesperson, Sarah, needs permission to access a special custom object:

> Discount Requests

You could create a Permission Set:

```text
Discount Request Access
```

and assign it to Sarah.

So:

```text
Sarah
 │
 ├── Profile
 │     ↓
 │   Basic Sales permissions
 │
 └── Permission Set
       ↓
   Extra Discount permissions
```

---

# 8. 🧠 Why Use Permission Sets?

Without Permission Sets, you might create lots of profiles:

```text
Sales User
Sales User + Discount
Sales User + Reports
Sales User + Discount + Reports
Sales User + Special Object
...
```

Congratulations, you've created a permission-management nightmare.

Instead, use a common Profile and add Permission Sets when someone needs extra access.

### Mental model

> **Profile = baseline access**

> **Permission Set = extra access**

---

# 9. 🛠️ How to Create a Permission Set

Suppose you want to create:

> **Discount Request Access**

### Step 1

Go to:

**Setup**

### Step 2

Search:

**Permission Sets**

### Step 3

Click:

**Permission Sets**

### Step 4

Click:

**New Permission Set**

### Step 5

Enter:

```text id="d6t8v0"
Label: Discount Request Access
```

Salesforce will generate the API name.

### Step 6

Click **Save**.

Now you have an empty Permission Set.

### Step 7

Open it.

You'll see sections for permissions.

For example:

**Object Settings**

### Step 8

Choose the object:

> Discount Request

### Step 9

Give the necessary permissions.

For example:

```text id="nqzvys"
✓ Read
✓ Create
✓ Edit
✗ Delete
```

### Step 10

Save.

Now the Permission Set is ready.

---

# 10. 👤 Assign the Permission Set to a User

Creating it isn't enough. Salesforce doesn't magically guess who deserves your carefully crafted permissions. Humanity has not yet achieved that level of administrative automation.

### Step 1

Open the Permission Set.

### Step 2

Click:

**Manage Assignments**

### Step 3

Click:

**Add Assignments**

### Step 4

Select the users.

For example:

```text
Sarah
Priya
```

### Step 5

Click:

**Assign**

Now:

```text
Sarah
 │
 ├── Profile
 └── Discount Request Access
```

She receives the additional permissions.

---

# 11. 👥 Permission Set Groups

Now imagine a company has several Permission Sets:

```text
Sales Reports
Opportunity Editing
Discount Requests
Customer Analytics
```

A particular type of employee needs **all four**.

Instead of assigning all four individually to every person, you can create a **Permission Set Group**.

Think:

> **Permission Set Group = bundle of Permission Sets.**

For example:

```text
Sales Manager Group
       │
       ├── Sales Reports
       ├── Opportunity Editing
       ├── Discount Requests
       └── Customer Analytics
```

Then assign the group to the Sales Managers.

Much easier.

---

# 12. 🛠️ How to Create a Permission Set Group

### Step 1

Go to:

**Setup → Permission Set Groups**

### Step 2

Click:

**New Permission Set Group**

### Step 3

Give it a name.

For example:

```text
Sales Manager Access
```

### Step 4

Save.

### Step 5

Add Permission Sets.

For example:

```text
Sales Reports
Opportunity Editing
Discount Requests
```

### Step 6

Save the group.

### Step 7

Assign the Permission Set Group to the appropriate users.

Now:

```text
Sales Manager
      │
      ↓
Sales Manager Access
      │
      ├── Permission Set A
      ├── Permission Set B
      └── Permission Set C
```

---

# 13. 🏢 Organization-Wide Defaults (OWD)

Now we move to **record-level security**.

**Organization-Wide Defaults**, commonly called **OWD**, define the **baseline level of access users have to records they don't own**.

This is a very important concept.

Think:

> **OWD = the starting point for record visibility.**

---

# 14. 🌍 Real-World Example

Suppose your company has 100 salespeople.

You have 10,000 Accounts.

You don't necessarily want every salesperson seeing every Account.

Maybe the requirement is:

> Salespeople should only see Accounts they own.

You can set the Account object's OWD to:

**Private**

Then:

```text
Account Object
      ↓
OWD = Private
      ↓
Users generally see
their own records
```

Other mechanisms can then open access further where appropriate.

---

# 15. 🔓 Common OWD Settings

For many objects, you'll encounter settings such as:

### Public Read/Write

Users can generally:

> See and edit records.

```text
Everyone
   ↓
Read ✓
Edit ✓
```

Very open.

---

### Public Read Only

Users can generally:

> See records but not edit records they don't own.

```text
Everyone
   ↓
Read ✓
Edit ✗
```

---

### Private

Users generally:

> Only see records they own or that are otherwise shared with them.

```text
Rahul
 ↓
Owns Account A
 ↓
Can see Account A

Account B
 ↓
Not shared
 ↓
Can't see it
```

This is more restrictive.

---

# 16. 🧠 Why Start With Restrictive Access?

Salesforce security generally follows a useful principle:

> **Start restrictive, then open access when necessary.**

Suppose the company wants employees to see only what they need.

You could start:

```text
OWD = Private
```

Then use things like:

* Role hierarchy
* Sharing rules
* Account teams
* Manual sharing
* Other sharing mechanisms

to grant additional access.

Think:

```text
OWD
 ↓
Baseline access
 ↓
Add additional access
 ↓
Specific users get what they need
```

---

# 17. 🛠️ How to Set Organization-Wide Defaults

### Step 1

Go to:

**Setup**

### Step 2

Search for:

**Sharing Settings**

### Step 3

Open:

**Sharing Settings**

### Step 4

Find:

**Organization-Wide Defaults**

You'll see objects and their current sharing settings.

For example:

| Object      | Default Access       |
| ----------- | -------------------- |
| Account     | Private              |
| Contact     | Controlled by Parent |
| Opportunity | Private              |
| Case        | Public Read/Write    |

The exact defaults depend on your org.

### Step 5

Click **Edit**.

### Step 6

Choose the appropriate access level for the object.

For example:

```text
Account → Private
```

### Step 7

Save.

Salesforce now uses that setting as the baseline for record access.

---

# 18. 🧩 How Permission Sets and OWD Work Together

This is where people commonly get confused.

They solve **different problems**.

### Permission Set

Answers:

> **"What can this user do?"**

For example:

```text
Can create Opportunities?
✓ Yes
```

### OWD

Answers:

> **"Which records can this user access?"**

For example:

```text
Can see Rahul's Opportunity?
Maybe not, depending on sharing.
```

So:

```text
PERMISSION SET
       ↓
What actions/features can I use?

OWD
       ↓
Which records can I access by default?
```

---

# 19. 🎯 Important Example

Suppose Sarah has:

```text
Profile
   ↓
Sales User

Permission Set
   ↓
Opportunity Editing
```

Her permissions say she **can edit Opportunities**.

But the Opportunity object has:

```text
OWD = Private
```

Sarah doesn't automatically get access to **every Opportunity**.

She can edit Opportunities that she has access to.

That's the key distinction.

> **Permission to edit an object does not automatically mean permission to edit every record of that object.**

---

# 20. 🧠 Full Security Model

Here's the mental model I want you to remember:

```text
                    USER
                      │
                      ↓
            Can they access Salesforce?
                      │
                      ↓
                 PROFILE
                      │
                      ↓
            What can they basically do?
                      │
                      ↓
              PERMISSION SETS
                      │
                      ↓
             What extra can they do?
                      │
                      ↓
             OBJECT PERMISSIONS
                      │
                      ↓
               Which objects?
                      │
                      ↓
              FIELD SECURITY
                      │
                      ↓
              Which fields?
                      │
                      ↓
                   OWD
                      │
                      ↓
          Which records by default?
                      │
                      ↓
        SHARING / ROLE HIERARCHY /
          TEAMS / OTHER ACCESS
                      │
                      ↓
          Additional record access
```

---

# 🧪 Real-World Scenario

Imagine a company with:

### Salesperson

```text
Profile:
Sales User
```

They need extra access to discount requests:

```text
Permission Set:
Discount Request Access
```

Sales managers need several extra permissions:

```text
Permission Set Group:
Sales Manager Access
```

And the company doesn't want every salesperson seeing every customer's data:

```text
Account OWD:
Private
```

So the final system might look like:

```text
                    SALESFORCE
                        │
              ┌─────────┴─────────┐
              ↓                   ↓
         Salesperson          Sales Manager
              │                   │
         Sales Profile       Sales Profile
              │                   │
       Permission Set       Permission Set Group
              │                   │
       Extra permissions   Multiple extra permissions
              │                   │
              └─────────┬─────────┘
                        ↓
                  Account OWD
                     Private
                        ↓
              Only appropriate records
```

That's a realistic Salesforce security setup.

---

# ⚠️ Three Things Not to Mix Up

### Profile vs Permission Set

**Profile:**

> Baseline permissions.

**Permission Set:**

> Additional permissions.

---

### Permission Set vs OWD

**Permission Set:**

> What can you do?

**OWD:**

> Which records can you access by default?

---

### Object Access vs Record Access

Being allowed to access the **Account object** doesn't mean you automatically have access to **every Account record**.

Think:

```text
Object permission
       ↓
"I can work with Accounts."

Record access
       ↓
"I can work with THIS Account."
```

Those are different layers.

---

# 🧠 Final Cheat Sheet

| Concept                  | Simple Meaning                                       |
| ------------------------ | ---------------------------------------------------- |
| **Profile**              | User's basic/baseline permissions                    |
| **Permission Set**       | Extra permissions for a user                         |
| **Permission Set Group** | Bundle of permission sets                            |
| **Object Permission**    | What a user can do with an object                    |
| **Field-Level Security** | Which fields a user can see/edit                     |
| **OWD**                  | Default record access for the organization           |
| **Sharing Rules**        | Give additional record access                        |
| **Role Hierarchy**       | Helps determine record visibility based on hierarchy |

### The golden mental model:

> **Profile + Permission Sets = what you can do.**

> **OWD + sharing mechanisms = which records you can access.**

> **Field-level security = which pieces of information you can see.**

Once that distinction clicks, Salesforce security stops looking like a pile of unrelated settings and starts looking like a layered system.

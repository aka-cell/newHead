
# Salesforce Flow Basics

This section is basically teaching you **how Salesforce automation works and how to think in terms of Flow**.

The big idea is:

> **Instead of making a person repeatedly perform the same steps, you can make Salesforce perform those steps automatically.**

For example:

**Without automation**

> Sales rep creates Opportunity → remembers to update Account → sends email → creates follow-up Task → updates another field.

**With Flow**

> Sales rep creates Opportunity → **Flow automatically does the rest.**

Human beings remain involved, unfortunately, but at least we can remove some of the repetitive clicking.

---

# 1. Explain the value of automation in Salesforce

## What is automation?

**Automation means configuring Salesforce to perform actions automatically when something happens.**

For example:

> When an Opportunity reaches **Closed Won**, automatically create a follow-up Task for the Account Owner.

The user doesn't have to remember to create the Task.

### Why automate?

Automation can:

* Save time
* Reduce manual work
* Reduce human errors
* Make business processes consistent
* Ensure important steps aren't forgotten
* Keep data synchronized
* Trigger notifications
* Create/update records automatically
* Enforce business rules

### Simple example

Suppose your company receives a new Lead.

Without automation:

```text
Lead created
     ↓
Salesperson notices it
     ↓
Salesperson creates Task
     ↓
Salesperson sends email
     ↓
Salesperson updates Lead
```

With automation:

```text
Lead created
     ↓
Flow runs
     ↓
Create Task
     ↓
Send notification
     ↓
Update Lead
```

The second version is generally more reliable.

---

# 2. Main ways to automate tasks in Salesforce

Salesforce has several automation technologies.

The important ones you'll encounter are:

| Automation             | What it does                |
| ---------------------- | --------------------------- |
| **Flow**               | Main modern automation tool |
| **Approval Processes** | Routes records for approval |
| **Apex**               | Code-based automation       |
| **Workflow Rules**     | Older automation technology |
| **Process Builder**    | Older automation technology |

### The important modern answer

For new Salesforce automation, **Flow is the primary tool you should learn**.

Salesforce has been moving customers away from older tools such as Workflow Rules and Process Builder toward Flow.

So if Trailhead asks:

> "Which automation tool should you use to automate business processes?"

The answer is frequently:

**Flow.**

---

# 3. Salesforce Flow vs Flow Builder vs Flow

This terminology causes unnecessary suffering.

They're related, but they're not the same thing.

## Salesforce Flow

**Salesforce Flow** is the overall automation technology/platform.

Think:

> **Flow = the automation system**

It allows Salesforce to execute a series of actions and logic.

---

## Flow Builder

**Flow Builder** is the visual tool you use to **build flows**.

Think:

> **Flow Builder = the workspace/editor**

You drag elements onto the canvas and connect them.

For example:

```text
Start
  ↓
Get Records
  ↓
Decision
 ↙    ↘
Yes    No
 ↓      ↓
Update  Create
Record  Task
```

You build this using Flow Builder.

---

## Flow

A **flow** is the actual automation you create.

So:

```text
Salesforce Flow
      ↓
Flow Builder
      ↓
You build a Flow
      ↓
The Flow executes automation
```

### Easy analogy

Think of cooking:

* **Salesforce Flow** = the cooking system
* **Flow Builder** = your kitchen/workspace
* **Flow** = the recipe you created

---

# 4. Identify opportunities to improve business processes with automation

This objective is less about clicking buttons and more about **thinking like a Salesforce administrator**.

You need to recognize:

> "This process is repetitive, predictable, and rule-based. Salesforce could probably do it."

Look for these situations.

### A. Repetitive tasks

Example:

> Every time a Lead is created, a Task must be created.

Good candidate for Flow.

---

### B. People forgetting steps

Example:

> After an Opportunity is Closed Won, someone must remember to create an onboarding Task.

Automate it.

---

### C. Data synchronization

Example:

> When an Account's status changes, update related records.

Potential automation opportunity.

---

### D. Notifications

Example:

> Notify the manager when an Opportunity exceeds ₹50 lakh.

Flow can handle this.

---

### E. Business rules

Example:

> If an Opportunity is marked Closed Lost, require a Loss Reason.

Depending on the requirement, you might use validation rules, Flow, or other Salesforce functionality.

---

### F. Record creation

Example:

> When a customer signs a contract, automatically create an onboarding record.

Flow can create the record.

---

## A useful question to ask

Whenever you see a Salesforce process, ask:

> **"Does a human really need to do this?"**

If the answer is:

> "No, Salesforce could determine when and how to do it."

You may have an automation opportunity.

---

# 5. Building blocks of a Flow

A Flow is constructed from several types of things called **Flow resources and elements**.

A simplified Flow looks like this:

```text
                 FLOW
                   │
          ┌────────┴────────┐
          │                 │
       Elements          Resources
          │                 │
     What Flow does     Information Flow
                       works with
```

The distinction is important.

## Elements

**Elements represent actions or logic inside the flow.**

Examples:

* Get Records
* Create Records
* Update Records
* Decision
* Assignment
* Loop

---

## Resources

**Resources represent things the Flow uses or stores.**

Examples:

* Variables
* Constants
* Formulas
* Text Templates
* Choices

Think:

> **Elements = what the Flow does**

> **Resources = information/tools the Flow uses while doing it**

---

# 6. Categories of Flow elements

Flow elements can broadly be thought of as three categories:

### 1. Interaction elements

These interact with the user.

Examples:

* **Screen**

A Screen can display information or ask the user to enter information.

Example:

```text
Screen
"Enter customer's preferred contact date"
```

---

### 2. Logic elements

These control what the Flow does.

Examples:

* **Decision**
* **Assignment**
* **Loop**

They determine the flow's behavior.

---

### 3. Data elements

These interact with Salesforce records.

Examples:

* **Get Records**
* **Create Records**
* **Update Records**
* **Delete Records**

These are extremely important.

---

## Example

Suppose we want:

> When an Opportunity becomes Closed Won, create a Task.

The Flow could look like:

```text
Start
  ↓
Get Opportunity
  ↓
Decision
"Is Stage = Closed Won?"
  ↓ YES
Create Task
```

Here:

* **Decision** = Logic
* **Create Records** = Data
* **Start** = Flow starting point

---

# 7. How variables work

Now we get into one of the most important Flow concepts.

A **variable stores information while the Flow is running.**

Think of a variable as a labeled container.

```text
Variable
┌─────────────────┐
│ AccountName     │
│ "Acme Ltd"      │
└─────────────────┘
```

The Flow can use that information later.

---

## Example

Suppose you have:

```text
AccountName = "Acme Ltd"
```

Later, you might use the variable in:

```text
Send Email
      ↓
"Hello {!AccountName}"
```

Salesforce substitutes the variable's value.

---

# 8. Types of variables

Trailhead will expect you to understand different variable types.

Common data types include:

### Text

Stores text.

```text
CustomerName = "Acme Corporation"
```

---

### Number

Stores numeric values.

```text
EmployeeCount = 250
```

---

### Currency

Stores monetary values.

```text
OpportunityAmount = ₹500000
```

---

### Boolean

Stores:

```text
True
False
```

Example:

```text
IsCustomerActive = True
```

Useful for yes/no decisions.

---

### Date

Stores a date.

```text
StartDate = 01/09/2026
```

---

### Date/Time

Stores both date and time.

```text
MeetingTime = 01/09/2026 10:30 AM
```

---

### Record

A **Record variable** stores an entire Salesforce record.

For example:

```text
Account Record
├── Id
├── Name
├── Phone
├── Industry
└── Owner
```

Instead of storing just the Account Name, you can store the Account record itself.

---

### Record Collection

Stores **multiple records**.

For example:

```text
Accounts
├── Acme
├── Salesforce
├── Microsoft
└── Google
```

A record collection is essentially a collection/list of records.

This becomes especially useful with **Loops**.

---

# 9. Create different types of variables

In Flow Builder, you can create resources.

Typically:

**Setup → Flows → New Flow**

Then inside Flow Builder:

**Manager → New Resource**

Select:

> **Resource Type → Variable**

Then configure things such as:

* API Name
* Data Type
* Default Value
* Whether it allows multiple values

For example:

### Creating a Text variable

```text
Resource Type: Variable
API Name: CustomerName
Data Type: Text
```

Now you have:

```text
CustomerName
```

which can hold text.

---

### Creating a Boolean variable

```text
Resource Type: Variable
API Name: IsApproved
Data Type: Boolean
Default Value: False
```

Now the Flow can change it:

```text
IsApproved = True
```

and use it in decisions.

---

# 10. Resources in Flow

This is another Trailhead favorite.

Resources are things that **store information or provide reusable values**.

Important resource types include:

| Resource                  | Purpose                                 |
| ------------------------- | --------------------------------------- |
| **Variable**              | Stores a value                          |
| **Constant**              | Stores a value that doesn't change      |
| **Formula**               | Calculates a value                      |
| **Text Template**         | Stores reusable text                    |
| **Choice**                | Provides an option for users            |
| **Picklist Choice Set**   | Gets choices from a picklist            |
| **Record Choice Set**     | Creates choices from Salesforce records |
| **Collection Choice Set** | Creates choices from a collection       |

Let's break these down.

---

# 11. Variable

We've covered this.

A variable stores information that can change.

Example:

```text
CustomerName
```

Value:

```text
"Acme"
```

Later:

```text
CustomerName
```

could become:

```text
"Microsoft"
```

---

# 12. Constant

A **Constant** stores a value that doesn't change during the Flow.

Example:

```text
Constant:
SupportEmail = support@company.com
```

Instead of typing that value repeatedly throughout the Flow, you reference the constant.

Think:

> Variable = can change

> Constant = fixed value

---

# 13. Formula

A **Formula** calculates something.

For example:

```text
Amount × 0.18
```

could calculate GST.

Or:

```text
TODAY() + 7
```

could calculate a date seven days from today.

Formula resources are useful when you need Salesforce to calculate something dynamically.

---

# 14. Text Template

A **Text Template** stores reusable blocks of text.

For example:

```text
Hello {!Account.Name},

Thank you for becoming a customer.

Your onboarding specialist will contact you shortly.
```

You can insert variables into the template.

So the actual email might become:

```text
Hello Acme Corporation,

Thank you for becoming a customer.
```

Text Templates are especially useful for:

* Emails
* Messages
* Screen text
* Notifications

---

# 15. Choice

A **Choice** represents an option a user can select.

Example:

```text
Preferred Contact Method

○ Email
○ Phone
○ WhatsApp
```

Each option can correspond to a value.

---

# 16. Picklist Choice Set

A **Picklist Choice Set** allows Flow to use the values from an existing Salesforce picklist.

Suppose Account has:

```text
Industry

Technology
Finance
Healthcare
Manufacturing
```

Instead of manually creating those options in Flow, you can use the picklist values.

---

# 17. Record Choice Set

A **Record Choice Set** allows users to choose from Salesforce records.

Example:

```text
Select Account:

○ Acme
○ Salesforce
○ Microsoft
○ Google
```

The choices come from Salesforce records.

This is particularly useful in **Screen Flows**.

---

# 18. Collection Choice Set

A **Collection Choice Set** provides choices from a collection of records.

Imagine your Flow already retrieved:

```text
Accounts Collection

Acme
Microsoft
Salesforce
Google
```

You can use those records as selectable choices.

---

# 19. Putting everything together

Here's a realistic example.

### Requirement

> When a new high-value Opportunity is created, notify the Opportunity Owner and create a follow-up Task.

The Flow could be:

```text
                    START
                      │
                      ↓
                 Get Records
                      │
                      ↓
                  DECISION
             Amount > ₹50 lakh?
                  /       \
                NO         YES
                │           │
                │           ↓
                │      Create Task
                │           │
                │           ↓
                │       Send Email
                │
                ↓
                  END
```

Behind the scenes, Flow might use:

### Elements

* Start
* Get Records
* Decision
* Create Records
* Send Email

### Resources

* Variables
* Formula
* Text Template

So you should start seeing the architecture:

```text
                  FLOW
                   │
        ┌──────────┴──────────┐
        │                     │
     ELEMENTS              RESOURCES
        │                     │
   What happens          Information used
        │                     │
 ┌──────┼──────┐       ┌──────┼─────────┐
 │      │      │       │      │         │
Get   Decision Create  Variable Formula Template
```

---

# 20. The most important distinction

If you're preparing for the Trailhead assessment, memorize this:

### Elements

**Perform work or control the flow.**

Examples:

* Get Records
* Create Records
* Update Records
* Delete Records
* Decision
* Assignment
* Loop
* Screen

### Resources

**Store or provide information used by the Flow.**

Examples:

* Variable
* Constant
* Formula
* Text Template
* Choice

That distinction makes a surprisingly large number of Flow questions much easier.

---

# 21. How you'd actually build a basic Flow

Let's make this practical.

Suppose the requirement is:

> When an Account is created, automatically create a follow-up Task.

### Step 1: Open Flow Builder

Go to:

**Setup → Flows → New Flow**

---

### Step 2: Choose the Flow type

For this requirement, you'd generally choose:

**Record-Triggered Flow**

Because the Flow should start when a record is created.

---

### Step 3: Choose the object

Select:

```text
Object: Account
```

---

### Step 4: Choose the trigger

Set:

```text
Trigger: A record is created
```

Now Salesforce knows:

> "Run this Flow whenever a new Account is created."

---

### Step 5: Add Create Records

Add:

**Create Records**

Configure it to create a Task.

For example:

```text
Subject = "Follow up with new Account"
Status = "Not Started"
Priority = "Normal"
```

You can also reference information from the triggering Account, such as:

```text
Related To ID = Account.Id
Assigned To ID = Account.OwnerId
```

---

### Step 6: Connect the elements

```text
Start
  ↓
Create Task
```

---

### Step 7: Save

Give the Flow a name.

For example:

```text
Create Follow-Up Task for New Account
```

---

### Step 8: Activate

This is crucial.

**Saving a Flow does not necessarily mean it is running.**

You need to **Activate** it.

That gives you:

```text
Build
 ↓
Save
 ↓
Activate
 ↓
Flow can run
```

---

# 22. Your mental model for Flow

When you encounter a Flow problem, think through these five questions:

### 1. When should it start?

```text
Record created?
Record updated?
User launches it?
Schedule?
```

### 2. What information does it need?

```text
Records?
Variables?
Formula?
Constants?
```

### 3. Does it need to make a decision?

```text
YES → Decision
NO  → continue
```

### 4. What work needs to happen?

```text
Create
Update
Delete
Get
Email
Screen
etc.
```

### 5. Does the Flow need to repeat something?

```text
YES → Loop
```

This mental model is more useful than memorizing a pile of element names like a Salesforce-flavored parrot.

---

# 23. What you should remember for the exam

### Automation

> Automation allows Salesforce to perform repetitive or rule-based work automatically.

### Salesforce Flow

> Salesforce's modern declarative automation technology.

### Flow Builder

> The visual tool used to create and configure flows.

### Elements

> The things a flow uses to perform actions or control its logic.

### Three major element categories

> **Interaction, Logic, Data**

### Variables

> Store values that a flow can use and potentially change while running.

### Record variable

> Stores one Salesforce record.

### Record Collection variable

> Stores multiple Salesforce records.

### Constant

> Stores a fixed value.

### Formula

> Calculates a value.

### Text Template

> Stores reusable text, often containing merge fields/resources.

### Choice

> Represents an option a user can select.

### Picklist Choice Set

> Gets choices from a Salesforce picklist.

### Record Choice Set

> Gets selectable choices from Salesforce records.

### Collection Choice Set

> Gets choices from a collection of records.

---

## The whole module in one picture

```text
                 AUTOMATION
                     │
                     ↓
              SALESFORCE FLOW
                     │
                     ↓
               FLOW BUILDER
                     │
          ┌──────────┴──────────┐
          ↓                     ↓
      ELEMENTS              RESOURCES
          │                     │
    What Flow does        Information it uses
          │                     │
    ┌─────┼──────┐        ┌─────┼───────────┐
    ↓     ↓      ↓        ↓     ↓           ↓
  Data  Logic  Interaction Variable Formula Template
    │     │      │
    ↓     ↓      ↓
  Get   Decision Screen
 Create Assignment
 Update Loop
 Delete
```

**The core idea:** Flow is basically Salesforce's way of turning a business process into a sequence of **events → information → decisions → actions**.

Once that mental model clicks, the later Flow modules become much less mysterious. The terminology still manages to multiply like rabbits, but at least the rabbits have names.


# Flow Builder Logic

This unit is where Flow stops being mostly **“get this record, create that record”** and starts teaching you how to build actual **logic**.

The central idea is:

> **Business requirement → flowchart → Flow elements → conditions → calculations → reusable subflows**

If the previous unit taught you how Flow **handles data**, this one teaches you how Flow **thinks**.

---

# 1. Interpret business requirements and visualize them in a flowchart

Before opening Flow Builder, you should translate the business requirement into a logical sequence.

Suppose the requirement says:

> When an Opportunity is Closed Won, check its amount. If it's greater than ₹50 lakh, create a high-priority Task. Otherwise, create a normal Task.

Don't immediately start dragging elements around like you're assembling IKEA furniture without the manual.

First convert the requirement into a flowchart:

```text
              Opportunity updated
                      ↓
              Is Stage Closed Won?
                 /          \
               NO            YES
               ↓              ↓
              END        Is Amount > ₹50L?
                          /          \
                        YES           NO
                         ↓             ↓
                    High Priority   Normal
                       Task           Task
```

This is **branching logic**.

The flowchart lets you understand the process before implementing it.

---

# 2. Build a Flow from business requirements

Once the process is clear, translate each step into a Flow element.

Our example becomes:

```text
Start
  ↓
Decision: Closed Won?
  ↓ YES
Decision: Amount > ₹50L?
  ↙              ↘
YES               NO
 ↓                 ↓
Assignment       Assignment
 ↓                 ↓
Create Task      Create Task
```

The important skill is learning to map requirements to elements.

| Requirement              | Flow element   |
| ------------------------ | -------------- |
| Get information          | Get Records    |
| Create record            | Create Records |
| Change record            | Update Records |
| Choose between paths     | Decision       |
| Change variable          | Assignment     |
| Repeat                   | Loop           |
| Ask user for information | Screen         |
| Calculate something      | Formula        |
| Reuse another flow       | Subflow        |

---

# 3. Branching logic with Decision

The **Decision** element allows a Flow to choose between different paths.

Think:

```text
                 Decision
                    │
          ┌─────────┴─────────┐
          ↓                   ↓
       Outcome A           Outcome B
```

For example:

> If Account Industry = Technology → create Technology Task.

> Otherwise → create General Task.

Flow:

```text
                  Decision
             Industry = Technology?
                 /          \
               YES           NO
                ↓             ↓
        Technology Task   General Task
```

---

## Creating a Decision

In Flow Builder:

**Add Element → Logic → Decision**

Give it a label, such as:

```text
Check Account Industry
```

Then define outcomes.

Example:

### Outcome: Technology

Condition:

```text
$Record.Industry Equals "Technology"
```

### Default Outcome

Everything else goes down the default path.

---

# 4. Why use a Default Outcome?

A Decision usually has:

* One or more explicit outcomes
* A **Default Outcome**

Example:

```text
Decision
│
├── Technology
│
├── Finance
│
├── Healthcare
│
└── Default
```

The Default path catches anything that doesn't match the other conditions.

This is useful because your Flow doesn't become a confused little machine when unexpected data appears.

---

# 5. Change the value of a Flow variable

This is what the **Assignment** element is for.

Suppose you have:

```text
Variable:
Priority
```

Initially:

```text
Priority = "Normal"
```

You want to change it to:

```text
Priority = "High"
```

Use:

**Assignment**

```text
Assignment
Priority = "High"
```

Flow now holds:

```text
Priority → High
```

---

# 6. Assignment element

The Assignment element can:

* Set a value
* Change a value
* Add to a number
* Subtract from a number
* Add records to collections
* Remove records from collections

For example:

```text
Amount = 500000
```

Assignment:

```text
Amount Add 100000
```

Result:

```text
Amount = 600000
```

---

# 7. Use a variable to accept data from multiple sources

This is a very useful concept.

Imagine you need a variable called:

```text
CustomerEmail
```

But the email could come from different places.

Maybe:

```text
Source 1 → Account.Email
Source 2 → Contact.Email
Source 3 → Running User.Email
```

You can use Assignments to put whichever value is appropriate into the same variable.

```text
Account.Email ────────┐
                      ↓
Contact.Email ───→ CustomerEmail
                      ↑
User.Email ───────────┘
```

The variable acts as a common destination.

---

## Example

Suppose:

> If a Contact has an email, use it. Otherwise use the Account's email.

You could build:

```text
Get Contact
    ↓
Decision
Has Contact Email?
   /       \
 YES        NO
  ↓          ↓
Assignment  Assignment
  ↓          ↓
Contact     Account
Email       Email
   \         /
    \       /
 CustomerEmail
```

Now downstream elements only need:

```text
{!CustomerEmail}
```

They don't care where the value came from.

That's a powerful design pattern.

---

# 8. Multiple paths with individual Assignments

Suppose different outcomes require different values.

```text
Decision
   │
   ├── VIP Customer
   │      ↓
   │   Assignment
   │   Priority = "High"
   │
   ├── Standard Customer
   │      ↓
   │   Assignment
   │   Priority = "Normal"
   │
   └── New Customer
          ↓
       Assignment
       Priority = "Low"
```

Each path has its own Assignment.

Later, all paths can converge:

```text
VIP ──────────┐
Standard ─────┼──→ Create Task
New ──────────┘
```

The Task simply uses:

```text
Priority = {!Priority}
```

This prevents you from creating three separate versions of the same downstream action.

---

# 9. Concatenate two text values

**Concatenation** means joining pieces of text together.

Suppose:

```text
FirstName = "Rahul"
LastName = "Sharma"
```

You want:

```text
Rahul Sharma
```

You can use a Formula resource.

Example:

```text
{!FirstName} & " " & {!LastName}
```

Result:

```text
Rahul Sharma
```

The `&` operator joins text values.

---

## Another example

Suppose:

```text
FirstName = "Rahul"
Company = "Acme"
```

Formula:

```text
"Hello " & {!FirstName} & ", welcome to " & {!Company}
```

Result:

```text
Hello Rahul, welcome to Acme
```

This is useful for:

* Email subjects
* Email bodies
* Chatter posts
* Task subjects
* Screen messages

---

# 10. Add and subtract numerical values

Flow can perform calculations.

Suppose:

```text
Amount = 500000
```

You can use Assignment:

```text
Amount Add 100000
```

Result:

```text
600000
```

Or:

```text
Amount Subtract 50000
```

Result:

```text
550000
```

You can also use formulas for more complex calculations.

For example:

```text
{!Amount} * 0.18
```

calculates 18% of Amount.

---

# 11. Add and subtract dates

Dates can also be manipulated.

Suppose:

```text
StartDate = September 1
```

You want a follow-up date seven days later.

Formula:

```text
{!StartDate} + 7
```

Result:

```text
September 8
```

Similarly:

```text
{!StartDate} - 7
```

gives a date seven days earlier.

This is useful for things like:

* Follow-up dates
* Renewal dates
* Deadlines
* Reminder dates
* Trial expiration

---

# 12. Date vs Date/Time

Don't confuse these.

### Date

Only the calendar date:

```text
September 1, 2026
```

### Date/Time

Date plus time:

```text
September 1, 2026 10:30 AM
```

The distinction matters when you're calculating schedules and deadlines.

---

# 13. Formula resources

A **Formula** resource calculates a value dynamically.

You create it through:

**Manager → New Resource → Formula**

Then specify:

* API Name
* Data Type
* Formula

For example:

```text
Resource Type: Formula
API Name: CalculateTax
Data Type: Currency

Formula:
{!Amount} * 0.18
```

Now Flow can reference:

```text
{!CalculateTax}
```

---

# 14. Why use a Formula?

Use a formula when a value needs to be **calculated dynamically** rather than manually assigned.

For example:

```text
Amount = ₹500,000
Tax = 18%
```

Instead of:

```text
Tax = ₹90,000
```

hardcoding the result, use:

```text
Amount × 0.18
```

Now:

```text
₹500,000 → ₹90,000
₹600,000 → ₹108,000
₹1,000,000 → ₹180,000
```

The calculation adapts automatically.

---

## Formula vs Assignment

This distinction matters.

### Assignment

Used to **set or change a value**.

```text
Priority = "High"
```

### Formula

Used to **calculate a value**.

```text
Amount * 0.18
```

Think:

> **Assignment changes. Formula calculates.**

---

# 15. Common Flow formula examples

### Text concatenation

```text
{!FirstName} & " " & {!LastName}
```

### Addition

```text
{!Amount} + {!AdditionalAmount}
```

### Subtraction

```text
{!Amount} - {!Discount}
```

### Multiplication

```text
{!Amount} * 0.18
```

### Date calculation

```text
{!StartDate} + 30
```

### Conditional value

You can also use functions such as `IF()`.

Conceptually:

```text
IF(
    {!Amount} > 5000000,
    "High",
    "Normal"
)
```

Result:

```text
Amount > ₹50L → High
Amount ≤ ₹50L → Normal
```

---

# 16. Subflows

Now we reach one of the most useful concepts in this unit.

A **Subflow** allows one Flow to call another Flow.

Think of it like a reusable function in programming.

Instead of rebuilding the same logic repeatedly:

```text
Flow A
  ↓
Subflow B
```

The parent Flow calls the child Flow when needed.

---

# 17. Why use a Subflow?

Suppose five different Flows need to perform:

```text
Create onboarding Task
Send welcome email
Post Chatter message
```

You could duplicate the logic five times.

That would be terrible.

Or create:

```text
Onboarding Subflow
```

Then:

```text
Flow A ──┐
Flow B ──┤
Flow C ──┼──→ Onboarding Subflow
Flow D ──┤
Flow E ──┘
```

Now the logic exists in one place.

If you change it, you update the Subflow rather than five separate Flows.

---

# 18. Parent Flow and referenced Flow

The terminology you'll encounter:

### Parent Flow

The Flow that calls another Flow.

### Referenced Flow / Subflow

The Flow being called.

Example:

```text
Parent Flow
     ↓
Subflow
     ↓
Reusable logic
```

---

# 19. Creating a Subflow

Suppose you already created:

```text
Send Customer Welcome
```

You can then create another Flow and add:

**Logic → Subflow**

Select:

```text
Send Customer Welcome
```

Now the parent Flow can execute that Flow.

Example:

```text
Start
  ↓
Decision
  ↓
Subflow: Send Customer Welcome
  ↓
Update Account
```

---

# 20. Passing data into a Subflow

This is extremely important.

Suppose your parent Flow knows:

```text
AccountId = 001XXXXXXXX
```

The Subflow needs that Account ID.

You can pass the value into a variable in the Subflow.

Conceptually:

```text
Parent Flow
AccountId
    │
    ↓
Subflow input variable
    │
    ↓
Get Account
```

For a variable to receive data from the parent Flow, it needs to be configured appropriately for input.

In Flow Builder, this is done by making the variable available for:

**Input**

---

# 21. Passing data back from the Subflow

The Subflow can also return information.

For example:

```text
Parent Flow
    ↓
AccountId
    ↓
Subflow
    ↓
CustomerRiskScore
    ↓
Parent Flow
```

The Subflow calculates:

```text
RiskScore = 85
```

Then returns it to the parent.

The variable in the referenced Flow needs to be configured as:

**Output**

So:

```text
Input:
Parent → Subflow

Output:
Subflow → Parent
```

---

# 22. Input and Output variables

Memorize this:

```text
INPUT
Parent Flow
     ↓
Subflow
```

The Subflow **receives** data.

And:

```text
OUTPUT
Subflow
     ↓
Parent Flow
```

The Subflow **returns** data.

A variable can be configured to support:

* Input
* Output
* Both

---

# 23. Example of Subflow communication

Imagine:

### Parent Flow

```text
Get Opportunity
      ↓
Subflow: Calculate Discount
      ↓
Update Opportunity
```

Parent sends:

```text
Opportunity Amount
```

to the Subflow.

```text
Amount
  ↓
Subflow
  ↓
Discount
```

The Subflow returns:

```text
Discount = ₹50,000
```

Then Parent Flow uses:

```text
Opportunity.Discount__c = {!Discount}
```

This is basically reusable logic with data moving in both directions.

---

# 24. Custom Permissions in a Decision

A **Custom Permission** allows you to control whether a particular user is allowed to perform some custom functionality.

Flow can check whether the running user has a particular custom permission.

This can be used inside a **Decision**.

Conceptually:

```text
                 Decision
                    ↓
          Has Custom Permission?
             /           \
           YES            NO
            ↓              ↓
       Do something      Don't
```

---

## Why use this?

Imagine you have an automation feature called:

> `Allow_Advanced_Approval`

You don't want to hardcode:

```text
IF User = Rahul
```

because that's brittle and rather embarrassing as an access-control strategy.

Instead:

```text
Custom Permission
        ↓
User has permission?
        ↓
Flow Decision
```

Then administrators can control who receives the functionality.

---

# 25. Nonlinear connections

Normally a Flow looks like:

```text
A → B → C → D
```

But sometimes you need a more complicated structure.

For example:

```text
       A
       ↓
       B
      / \
     C   D
      \ /
       E
```

This is a **nonlinear connection**.

Flow Builder allows elements to connect in different directions so you can represent branching and converging logic.

---

## Example

```text
Start
  ↓
Decision
 /    \
A      B
 \    /
  \  /
   C
```

Both paths eventually reach the same element.

This is useful because you don't necessarily need to duplicate the same downstream logic.

---

# 26. Cut and paste elements

Flow Builder also lets you reorganize your Flow.

You can:

* Select elements
* Cut them
* Paste them elsewhere
* Move them around the canvas
* Reconnect them

This is mainly a **Flow Builder productivity feature**.

It becomes useful when your Flow gets complicated.

Instead of deleting and rebuilding an element because you placed it on the wrong side of the canvas, you can move it.

Humanity has finally invented copy-paste for boxes.

---

# 27. A complete example

Let's combine nearly everything in this unit.

### Requirement

> When an Opportunity is updated:
>
> * If it is Closed Won, check the amount.
> * If amount exceeds ₹50 lakh, calculate a 10% onboarding fee.
> * Otherwise calculate a 5% onboarding fee.
> * Store the result.
> * Call a reusable Subflow.
> * The Subflow creates a Task.
> * The Subflow returns a Task ID.
> * Update the Opportunity with the Task ID.

---

## Step 1: Start

```text
Record-Triggered Flow
        ↓
Opportunity updated
```

---

## Step 2: Decision

```text
Is Stage = Closed Won?
       /       \
     NO         YES
     ↓           ↓
    END       Continue
```

---

## Step 3: Calculate dynamically

Formula:

```text
IF(
    {!$Record.Amount} > 5000000,
    {!$Record.Amount} * 0.10,
    {!$Record.Amount} * 0.05
)
```

So:

```text
₹60L → ₹6L fee
₹30L → ₹1.5L fee
```

No hardcoded result.

---

## Step 4: Assignment

Store the formula result in:

```text
OnboardingFee
```

---

## Step 5: Call Subflow

```text
Parent Flow
     ↓
Subflow
```

Pass:

```text
OpportunityId
OnboardingFee
```

as inputs.

---

## Step 6: Subflow creates Task

```text
Subflow
   ↓
Create Records
   ↓
Task
```

The Subflow then stores the new Task's ID.

---

## Step 7: Return Task ID

Configure:

```text
TaskId
```

as an **Output** variable.

```text
Subflow
   ↓
TaskId
   ↓
Parent Flow
```

---

## Step 8: Update Opportunity

Parent Flow uses:

```text
$Record.Id
```

to identify the Opportunity and updates:

```text
Onboarding_Task_Id__c = {!TaskId}
```

Complete structure:

```text
                START
                  ↓
            Decision
        Closed Won?
          /       \
        NO         YES
        ↓           ↓
       END       Formula
                    ↓
               Assignment
                    ↓
                 Subflow
                    ↓
               Create Task
                    ↓
              Output TaskId
                    ↓
             Update Opportunity
                    ↓
                   END
```

That's a real automation architecture, not just Trailhead trivia.

---

# 28. The concepts you absolutely need to understand

Here's the compact version for your notes.

| Concept                  | Meaning                                                   |
| ------------------------ | --------------------------------------------------------- |
| **Decision**             | Chooses between different paths                           |
| **Outcome**              | A possible result/path from a Decision                    |
| **Default Outcome**      | Path taken when no other outcome matches                  |
| **Assignment**           | Changes or sets variable values                           |
| **Formula**              | Calculates a dynamic value                                |
| **Concatenation**        | Combines text values                                      |
| **Subflow**              | Calls another reusable Flow                               |
| **Parent Flow**          | Flow that calls a Subflow                                 |
| **Input variable**       | Receives data from the calling Flow                       |
| **Output variable**      | Sends data back to the calling Flow                       |
| **Custom Permission**    | Controls custom functionality for authorized users        |
| **Nonlinear connection** | Connects Flow elements through branching/converging paths |

---

# 29. The most important distinctions

### Decision vs Assignment

**Decision:**

> "Which path should I take?"

```text
Amount > ₹50L?
YES → Path A
NO → Path B
```

**Assignment:**

> "What value should this variable have?"

```text
Priority = "High"
```

---

### Assignment vs Formula

**Assignment:**

```text
Priority = "High"
```

**Formula:**

```text
Amount * 0.10
```

Assignment **sets/changes**.

Formula **calculates**.

---

### Parent Flow vs Subflow

**Parent Flow:**

> Calls another Flow.

**Subflow:**

> Reusable Flow being called.

---

### Input vs Output

```text
INPUT
Parent → Subflow
```

```text
OUTPUT
Subflow → Parent
```

---

# 30. The mental model for this entire unit

When given a business requirement, work through this sequence:

```text
                 BUSINESS REQUIREMENT
                         ↓
                    FLOWCHART
                         ↓
              What decisions exist?
                         ↓
                    DECISION
                  /           \
                 /             \
              PATH A          PATH B
                ↓                ↓
           ASSIGNMENTS      ASSIGNMENTS
                \                /
                 \              /
                  ↓            ↓
                    CALCULATIONS
                         ↓
                      FORMULAS
                         ↓
                 REUSABLE LOGIC?
                    /       \
                  YES        NO
                   ↓          ↓
                SUBFLOW    Continue
                   ↓
              INPUT / OUTPUT
                   ↓
                 ACTION
```

The fundamental pattern is:

> **Decision determines the path. Assignment changes the state. Formula calculates values. Subflow reuses logic.**

Once you understand those four ideas, most of the remaining Flow Builder logic is just Salesforce giving familiar programming concepts different names so administrators can feel special about not writing code.

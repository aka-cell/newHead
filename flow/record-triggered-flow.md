
# Record-Triggered Flows

This is one of the **most important Flow topics** because Record-Triggered Flows are what let Salesforce react automatically when records are **created, updated, or deleted**.

The basic idea is:

> **A record changes → Salesforce notices → Flow runs → Flow performs actions.**

For example:

```text
Opportunity Stage changes to Closed Won
              ↓
      Record-Triggered Flow
              ↓
       Create Contract
              ↓
       Notify Sales Team
```

No salesperson needs to remember the steps. Humans remain useful for approximately 14% of the process.

---

# 1. What is a Record-Triggered Flow?

A **Record-Triggered Flow** starts automatically when a Salesforce record is:

* Created
* Updated
* Deleted

You define the object and the event that should trigger the Flow.

For example:

> When an Opportunity is created, run this Flow.

or:

> When an Account is updated, run this Flow.

or:

> When a Case is deleted, run this Flow.

---

# 2. Uses for Record-Triggered Flows

Use them when the automation should happen **because something happens to a record**.

Common examples:

### Create related records

> When an Account is created → create a follow-up Task.

### Update related records

> When Opportunity becomes Closed Won → update the Account.

### Send notifications

> When Case Priority becomes Critical → notify the support manager.

### Enforce business processes

> When a Lead reaches a certain status → assign follow-up work.

### Start downstream processes

> When Opportunity becomes Closed Won → start customer onboarding.

The important question is:

> **"Should Salesforce automatically react when a record changes?"**

If yes, a Record-Triggered Flow is a strong candidate.

---

# 3. The three types of flow triggers

Trailhead is referring to the three basic events that can trigger a Record-Triggered Flow.

## 1. Record is created

Example:

> When a new Account is created, create a welcome Task.

```text id="u5e0y6"
Account Created
      ↓
Flow Runs
      ↓
Create Task
```

---

## 2. Record is updated

Example:

> When an Opportunity's Stage changes to Closed Won, create a Contract.

```text id="k3f6pd"
Opportunity Updated
       ↓
Stage = Closed Won?
       ↓
Flow Runs
```

---

## 3. Record is deleted

Example:

> When a custom record is deleted, perform some cleanup action.

```text id="i5t7j1"
Record Deleted
      ↓
Flow Runs
```

---

# 4. How to choose the correct trigger

Suppose the requirement says:

> "When a new Case is created..."

Choose:

**A record is created**

If it says:

> "When a Case's Priority changes..."

Choose:

**A record is updated**

If it says:

> "When a Case is deleted..."

Choose:

**A record is deleted**

Simple, but Trailhead likes testing whether you actually read the sentence.

---

# 5. Components of a Record-Triggered Flow

When creating one, you'll configure several important pieces.

Go to:

**Setup → Flows → New Flow → Record-Triggered Flow**

You generally specify:

### Object

Which Salesforce object triggers the Flow?

Example:

```text id="s8y0d1"
Object = Opportunity
```

### Trigger

What happens to the record?

```text id="uk7s4k"
Created
Updated
Deleted
Created or Updated
```

### Entry Conditions

Which records should actually trigger the Flow?

Example:

```text id="j8u6e1"
Stage Equals "Closed Won"
```

### When to Run

For updates, you can control whether the Flow runs every time matching criteria are true or only when the record **changes to meet** the criteria.

### Optimize the Flow

You choose between:

* **Fast Field Updates**
* **Actions and Related Records**

These are very important.

---

# 6. Fast Field Updates

Fast Field Updates is used when the Flow needs to **update fields on the record that triggered it**.

It's also called a **before-save flow**.

Example:

> When an Account is created, automatically set a custom field called `Customer_Type__c` to "New".

```text id="t4dj9n"
Account Created
      ↓
Flow
      ↓
Customer_Type__c = "New"
```

You don't need to create a separate Update Records operation for the triggering Account.

That's because the Flow is running **before the record is saved**.

---

# 7. Why Fast Field Updates are fast

The Flow modifies the record **before Salesforce saves it**.

Conceptually:

```text id="4xjj1h"
Record
  ↓
Flow
  ↓
Modify fields
  ↓
Save record
```

Instead of:

```text id="3xy0qv"
Record
  ↓
Save
  ↓
Flow
  ↓
Update record again
```

The first approach avoids an additional database update.

So:

> **Fast Field Updates = use when you only need to change fields on the triggering record.**

---

# 8. When should you use Fast Field Updates?

Use it when your requirement is something like:

> "When the Account is saved, set Field X based on Field Y."

Examples:

### Set a classification

```text
Revenue > ₹1 crore
      ↓
Customer Tier = "Enterprise"
```

### Calculate a value

```text
Quantity × Price
      ↓
Total
```

### Populate a field

```text
If Industry = Healthcare
      ↓
Segment = Healthcare
```

These are excellent Fast Field Update scenarios.

---

# 9. Actions and Related Records

The other optimization option is:

**Actions and Related Records**

This is essentially an **after-save flow**.

Use it when you need to perform actions beyond simply changing fields on the triggering record.

Examples:

* Create another record
* Update related records
* Send an email
* Post to Chatter
* Submit for approval
* Call a Subflow
* Perform other actions

Example:

> When Opportunity becomes Closed Won, create a Contract.

```text id="vgt0km"
Opportunity saved
      ↓
Flow
      ↓
Create Contract
```

That's an **Actions and Related Records** situation.

---

# 10. Fast Field Updates vs Actions and Related Records

This distinction is extremely important.

| Fast Field Updates                   | Actions and Related Records         |
| ------------------------------------ | ----------------------------------- |
| Before-save                          | After-save                          |
| Very fast                            | More flexible                       |
| Update triggering record's fields    | Perform actions/related-record work |
| Doesn't need separate Update Records | Can create/update other records     |
| Good for simple field changes        | Good for broader automation         |

### Memorize:

> **Only changing fields on the triggering record? → Fast Field Updates**

> **Need to create/update related records or perform actions? → Actions and Related Records**

---

# 11. Options for when a Flow runs on record updates

Suppose your Flow is triggered when an Account is updated.

You can configure **when to run the Flow for updates**.

There are two important approaches.

## Option 1: Every time the record is updated and meets the conditions

Example:

Condition:

```text id="twk8tu"
Industry = Technology
```

If the Account is updated while it still meets that condition, the Flow can run again.

```text id="3b5v2s"
Update #1 → Technology → Run
Update #2 → Technology → Run
Update #3 → Technology → Run
```

---

## Option 2: Only when the record changes to meet the conditions

This is useful when you only want the automation to happen when the record **enters** the condition.

Example:

```text id="g72x6e"
Industry = Finance
       ↓
Update
       ↓
Industry = Technology
       ↓
Flow runs
```

But if it was already Technology and gets updated again:

```text id="u7h3z4"
Technology
   ↓
Update another field
   ↓
Still Technology
   ↓
Flow doesn't run
```

This prevents repeated automation.

---

# 12. Why this distinction matters

Imagine:

> When Opportunity Stage becomes Closed Won, create a Contract.

You definitely don't want:

```text
Closed Won
   ↓
Create Contract

Salesperson changes Amount
   ↓
Still Closed Won
   ↓
Create another Contract
```

Now you've got two contracts because someone changed an amount. Humanity has once again invented a problem.

Instead, you want:

> Run **only when the Opportunity changes to meet the Closed Won condition**.

So:

```text id="iqt8eq"
Prospecting
    ↓
Negotiation
    ↓
Closed Won
    ↓
FLOW RUNS
```

Then:

```text id="r4g9hj"
Closed Won
    ↓
Amount changes
    ↓
No new trigger
```

---

# 13. Build a Flow that creates a draft Contract from an Opportunity change

Let's work through the objective's example.

### Requirement

> When an Opportunity changes to Closed Won, automatically create a draft Contract.

---

## Step 1: Create Flow

Go to:

**Setup → Flows → New Flow**

Select:

**Record-Triggered Flow**

---

## Step 2: Choose Object

Select:

```text id="2m07sf"
Object = Opportunity
```

---

## Step 3: Configure Trigger

Choose:

```text id="78o7qul"
Trigger:
A record is updated
```

---

## Step 4: Entry Conditions

Set:

```text id="l5zqwu"
Stage Equals Closed Won
```

Then configure the Flow so it runs when the record **changes to meet the condition**.

This is important.

---

## Step 5: Choose optimization

Because we're creating a related Contract:

Choose:

**Actions and Related Records**

---

## Step 6: Add Create Records

Add:

**Create Records**

Object:

```text id="m7b1y3"
Contract
```

Then populate the necessary fields.

For example:

```text id="e5v6hc"
AccountId = {!$Record.AccountId}
Status = "Draft"
StartDate = ...
```

Depending on your org's configuration, additional required Contract fields may need to be populated.

---

## Step 7: Connect the elements

```text id="j5aq9c"
Start
  ↓
Create Contract
  ↓
End
```

---

## Step 8: Save and Activate

Give it a meaningful name such as:

```text id="n6os0w"
Create Draft Contract on Closed Won
```

Then:

**Save → Activate**

---

# 14. Scheduled paths

Sometimes you don't want an action to happen immediately.

You might want:

> "When Opportunity becomes Closed Won, wait 7 days, then send an email."

This is where **Scheduled Paths** come in.

Conceptually:

```text id="8jhz0w"
Opportunity Closed Won
          ↓
      Record Flow
          ↓
    Scheduled Path
          ↓
       7 days
          ↓
      Send Email
```

The Flow is triggered now, but a particular action is scheduled for later.

---

# 15. Why use a Scheduled Path?

Typical examples:

### Follow-up

> 3 days after a Case is closed, send a customer survey.

### Renewal

> 30 days before an Account's contract end date, create a Task.

### Onboarding

> 7 days after customer creation, send a reminder.

### Escalation

> 24 hours after a Case is opened, check whether it has been resolved.

Scheduled Paths are ideal when the action depends on **time relative to a record**.

---

# 16. How to create a Scheduled Path

When configuring a Record-Triggered Flow, you can define a scheduled path.

You'll specify a **time source**, such as a date/date-time field, and an offset.

Conceptually:

```text id="ocv4h5"
Date Field
   ↓
+ 7 Days
   ↓
Scheduled Path
   ↓
Action
```

For example:

```text id="9i4b1u"
Contract End Date
       ↓
30 Days Before
       ↓
Create Renewal Task
```

The key idea:

> **The scheduled path uses a record-related date/time to determine when the scheduled actions should execute.**

---

# 17. Flow Trigger Explorer

**Flow Trigger Explorer** helps you understand which automations are associated with an object and when they run.

This becomes especially useful when an org has many Flows.

Because eventually someone creates:

```text
Account Automation 1
Account Automation 2
Account Automation 3
Account Automation 4
Account Automation 5
...
```

and nobody remembers why.

Flow Trigger Explorer gives you visibility into the automation landscape.

---

# 18. What Flow Trigger Explorer shows

It can help you see automation associated with an object and trigger.

For example:

```text id="7t3rgu"
Account
   │
   ├── Before-save Flow
   ├── After-save Flow
   ├── Scheduled Flow
   └── Other automation
```

You can inspect the flows associated with the object's lifecycle.

---

# 19. Changing Flow execution order

Suppose you have several record-triggered Flows on the same object.

Example:

```text id="tq3f3g"
Account Update
     ↓
Flow A
Flow B
Flow C
```

Sometimes **order matters**.

For example:

```text id="v0lqv4"
Flow A:
Set Customer Tier

Flow B:
Check Customer Tier
```

If Flow B runs before Flow A, the result may be wrong.

Flow Trigger Explorer can be used to manage the order in which record-triggered flows run.

Conceptually:

```text id="9s6k7e"
1. Flow A
2. Flow B
3. Flow C
```

Instead of an automation free-for-all.

---

# 20. Why execution order matters

Imagine:

### Flow 1

```text
Set Status = "Approved"
```

### Flow 2

```text
If Status = Approved
    Create Task
```

If Flow 2 runs before Flow 1:

```text
Flow 2
 ↓
Status isn't Approved
 ↓
Nothing happens

Flow 1
 ↓
Status = Approved
```

If Flow 1 runs first:

```text
Flow 1
 ↓
Status = Approved
 ↓
Flow 2
 ↓
Create Task
```

So controlling order can be important when multiple automations interact.

---

# 21. Time-Based Automations page

Scheduled actions don't execute immediately.

Salesforce needs to keep track of them.

The **Time-Based Automations** page lets you monitor pending scheduled actions for individual Flow instances.

Think:

```text id="i1q46b"
Flow triggered
      ↓
Scheduled action created
      ↓
Waiting...
      ↓
Scheduled execution
```

The Time-Based Automations page helps you inspect what is currently waiting.

---

# 22. Example of pending scheduled automation

Suppose:

> When Opportunity becomes Closed Won, send a follow-up email 7 days later.

Today:

```text id="b9f1nd"
Opportunity → Closed Won
```

Flow schedules:

```text id="8z1f9h"
Send Email
September 8
```

You can inspect pending scheduled actions through the Time-Based Automations area.

This is useful for troubleshooting.

For example:

> "Why hasn't the scheduled action happened yet?"

You can inspect whether it is actually queued.

---

# 23. Complete example combining the concepts

Let's build a more realistic process.

### Business requirement

> When an Opportunity changes to Closed Won:
>
> 1. Create a Draft Contract immediately.
> 2. Create a follow-up Task 3 days later.
> 3. Send a reminder 7 days later.
> 4. Only perform this automation when the Opportunity actually changes into Closed Won.

Flow design:

```text id="w4m3ju"
                 Opportunity Updated
                         ↓
               Stage changed to
                  Closed Won?
                   /       \
                 NO         YES
                 ↓           ↓
                END     Create Contract
                             │
                 ┌───────────┴───────────┐
                 ↓                       ↓
          Scheduled Path 1        Scheduled Path 2
             +3 Days                 +7 Days
                 ↓                       ↓
          Create Task              Send Email
```

This is a very realistic Record-Triggered Flow.

---

# 24. Fast Field Updates vs Scheduled Paths

One subtle point:

A **Fast Field Update** flow is designed for changing fields on the triggering record before save.

A **Scheduled Path** is about performing actions later.

So if your requirement says:

> "Immediately calculate and set Customer Tier."

Think:

**Fast Field Updates**

If it says:

> "Three days later, create a follow-up Task."

Think:

**Scheduled Path + Actions and Related Records**

---

# 25. Decision tree for choosing your Flow configuration

When Trailhead gives you a business requirement, use this:

```text
          Does a record event start it?
                    ↓
                   YES
                    ↓
          Record-Triggered Flow
                    ↓
          ┌─────────┴─────────┐
          ↓                   ↓
   Change triggering      Need actions /
      record fields?      related records?
          ↓                   ↓
        YES                  YES
          ↓                   ↓
 Fast Field Updates   Actions & Related Records
                              ↓
                    Need something later?
                         /          \
                       YES           NO
                        ↓             ↓
                Scheduled Path     Run now
```

This is probably the most useful diagram in the whole unit.

---

# 26. What to remember about updates

This is one of the likely assessment areas.

Suppose condition:

```text
Stage = Closed Won
```

There are two different behaviors:

### Run every time conditions are met

```text
Closed Won → Update → Flow
Closed Won → Update → Flow
Closed Won → Update → Flow
```

### Run only when record changes to meet conditions

```text
Negotiation
    ↓
Closed Won → Flow

Closed Won
    ↓
Amount changes
    ↓
No Flow
```

For one-time transitions such as:

> "When Stage becomes Closed Won..."

the second option is usually what you want.

---

# 27. Key terms to memorize

| Term                            | Meaning                                                          |
| ------------------------------- | ---------------------------------------------------------------- |
| **Record-Triggered Flow**       | Automatically runs when a record is created, updated, or deleted |
| **Fast Field Updates**          | Before-save Flow for changing fields on the triggering record    |
| **Actions and Related Records** | After-save Flow for actions and related-record operations        |
| **Entry Conditions**            | Determine which records qualify for the Flow                     |
| **Scheduled Path**              | Delays actions until a specified time                            |
| **Flow Trigger Explorer**       | Shows and manages record-triggered automation for objects        |
| **Execution Order**             | Determines the sequence of multiple record-triggered flows       |
| **Time-Based Automations**      | Shows pending scheduled automation actions                       |

---

# 28. The three trigger types

Burn this into your notes:

```text
Record-Triggered Flow

       ┌──────────────┐
       │   RECORD     │
       └──────┬───────┘
              │
       ┌──────┼────────┐
       ↓      ↓        ↓
    Created Updated  Deleted
```

---

# 29. The two optimization choices

Also memorize:

```text
              RECORD-TRIGGERED FLOW
                       │
              How should it run?
                       │
          ┌────────────┴────────────┐
          ↓                         ↓
 Fast Field Updates       Actions & Related Records
          │                         │
      Before-save                After-save
          │                         │
 Change triggering          Create/update related
 record's fields            records / actions
```

---

# 30. Final mental model

When you see a Record-Triggered Flow requirement, ask these questions **in order**:

### 1. What event starts the Flow?

```text
Created?
Updated?
Deleted?
```

### 2. Which records should trigger it?

```text
Entry Conditions
```

### 3. If updated, should it run every time or only when conditions become true?

This prevents duplicate automation.

### 4. Am I only changing fields on the triggering record?

```text
YES → Fast Field Updates
```

### 5. Do I need to create/update related records or perform actions?

```text
YES → Actions and Related Records
```

### 6. Should something happen later?

```text
YES → Scheduled Path
```

### 7. Are multiple Flows running on the same object?

```text
Use Flow Trigger Explorer
```

### 8. Are scheduled actions waiting to execute?

```text
Check Time-Based Automations
```

The entire unit boils down to:

> **Record event → conditions → choose before-save or after-save → perform immediate actions or schedule them → manage multiple automations and pending work.**

Once you can look at a business requirement and immediately translate it into that sequence, you've understood Record-Triggered Flows rather than merely memorized Trailhead vocabulary.

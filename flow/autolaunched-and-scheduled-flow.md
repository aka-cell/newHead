
# Autolaunched and Scheduled Flows

This unit introduces two important Flow types:

1. **Autolaunched Flows**: flows that run **without showing screens**.
2. **Schedule-Triggered Flows**: flows that run **automatically at a specified time**.

The big distinction is **what causes the Flow to start**.

```text
                    FLOW
                      │
          ┌───────────┴───────────┐
          ↓                       ↓
    User/System calls it      Time arrives
          ↓                       ↓
    Autolaunched Flow       Scheduled Flow
```

Unlike a Screen Flow, neither is primarily about asking the user questions.

---

# 1. What is an Autolaunched Flow?

An **Autolaunched Flow** runs without user interaction through screens.

It performs logic and actions automatically when something else tells it to run.

For example:

> A custom button is clicked → launch Flow → create a Task.

```text id="7y4z1p"
Custom Button
     ↓
Autolaunched Flow
     ↓
Create Task
```

Another example:

> Another Flow calls a reusable Flow to perform common logic.

```text id="d2w9kp"
Parent Flow
    ↓
Autolaunched Flow
    ↓
Perform reusable work
```

So the basic idea is:

> **Autolaunched Flow = Flow that runs in the background without screens.**

---

# 2. Autolaunched Flow (No Trigger)

This distinction is important.

When you create:

**Setup → Flows → New Flow**

you'll encounter different ways a Flow can be started.

An **Autolaunched Flow (No Trigger)** is a Flow that has **no built-in trigger**.

It doesn't say:

> "Start when an Account changes."

It doesn't say:

> "Start every Monday."

Instead, **something else has to invoke it**.

Think:

```text id="7r5k3q"
Autolaunched Flow
      ↑
      │
Something must call it
```

---

# 3. How is this different from other autolaunched flows?

This terminology can be confusing.

### Autolaunched Flow (No Trigger)

Has **no built-in start event**.

Something external or another automation must launch it.

Examples:

```text id="4t8j2w"
Button
API
Parent Flow
Apex
```

---

### Record-Triggered Flow

Has a record event:

```text id="k7n3s8"
Record Created
Record Updated
Record Deleted
```

That event automatically starts the Flow.

---

### Schedule-Triggered Flow

Has a time-based trigger:

```text id="3z7c5p"
Every day at 8:00 AM
```

---

### Screen Flow

Has a user interaction:

```text id="j5v8s1"
User launches
     ↓
Screen
```

So:

| Flow Type                          | What starts it?                 |
| ---------------------------------- | ------------------------------- |
| **Screen Flow**                    | User interaction                |
| **Record-Triggered Flow**          | Record event                    |
| **Schedule-Triggered Flow**        | Time/schedule                   |
| **Autolaunched Flow (No Trigger)** | Something explicitly invokes it |

---

# 4. Why use an Autolaunched Flow?

Use one when you have reusable logic that shouldn't require a screen.

Good candidates include:

### Reusable processes

> Several Flows need to create the same onboarding Tasks.

Create one Autolaunched Flow and reuse it.

```text id="j7s8k4"
Flow A ──┐
Flow B ──┼──→ Autolaunched Flow
Flow C ──┘
```

---

### Button-driven actions

> User clicks "Generate Contract."

```text id="m4q6x1"
Button
  ↓
Flow
  ↓
Generate Contract
```

---

### API integrations

An external system can invoke a Flow.

---

### Apex

Apex can invoke an autolaunched Flow when appropriate.

---

# 5. Ways to run an Autolaunched Flow

An Autolaunched Flow can be invoked in several ways.

Common options include:

* Another Flow using **Subflow**
* A custom button
* Apex
* API/integration mechanisms
* Other Salesforce automation mechanisms that support invoking flows

The key concept:

> **The Flow doesn't decide when to run. Something else tells it to run.**

---

# 6. Display the Flow trigger on a Flow list view

When you have many Flows, you need to know how each one starts.

Salesforce's Flow list can show information such as the **trigger** associated with each Flow.

For example:

```text id="j2p8hf"
Flow Name                         Trigger
────────────────────────────────────────────
Create Account Task               Record-Triggered
Customer Onboarding               Screen
Nightly Cleanup                   Schedule
Generate Contract                 No Trigger
```

This is useful when administering a Salesforce org because you can quickly identify:

> "What actually causes this Flow to execute?"

---

# 7. Create a Flow that runs from a custom button

Let's make a practical example.

### Requirement

> Add a button to an Opportunity that creates a follow-up Task when clicked.

Flow:

```text id="z6x3v9"
Custom Button
      ↓
Autolaunched Flow
      ↓
Create Task
```

---

## Step 1: Create the Flow

Go to:

**Setup → Flows → New Flow**

Select:

**Autolaunched Flow (No Trigger)**

This creates a Flow with no screen and no automatic trigger.

---

## Step 2: Create an input variable

The Flow needs to know **which Opportunity** the user clicked the button on.

Create a variable:

```text id="5b7v1p"
API Name: RecordId
Data Type: Text
Available for input: ✓
```

This allows the button to pass the Opportunity's Record ID into the Flow.

---

## Step 3: Use the Record ID

Now Flow has:

```text id="m0v8s3"
RecordId
   ↓
Opportunity ID
```

You can use it to retrieve the Opportunity.

Add:

**Get Records**

```text id="5j7v8p"
Object: Opportunity
Condition:
Id Equals {!RecordId}
```

Now the Flow knows which Opportunity is being processed.

---

## Step 4: Create the Task

Add:

**Create Records**

Object:

```text id="9u2s4c"
Task
```

Set fields such as:

```text id="8s0v6j"
Subject = "Follow up on Opportunity"
WhatId = {!RecordId}
OwnerId = {!Opportunity.OwnerId}
Status = "Not Started"
Priority = "Normal"
```

Flow:

```text id="d8h3g5"
Start
 ↓
Get Opportunity
 ↓
Create Task
 ↓
End
```

---

# 8. Create a custom button that runs the Flow

Now you need to connect the button to the Flow.

The exact setup depends on the Salesforce interface and button/action type you're using, but the conceptual process is:

```text id="y8p3t5"
Flow
 ↓
Make it available to be invoked
 ↓
Create custom action/button
 ↓
Pass current record ID
 ↓
Place button on record page
```

The critical part is that the Flow needs to receive the current record's ID.

---

# 9. Sending data from a custom button to Flow

This is an important objective.

Suppose you're on:

```text id="k3r6m2"
Opportunity: Enterprise Deal
```

Salesforce knows the current record's ID.

The button can pass that value into the Flow's input variable:

```text id="a8n6p4"
Current Opportunity
       ↓
Record ID
       ↓
Flow Input Variable
       ↓
RecordId
```

The Flow then uses:

```text id="q7c3z1"
{!RecordId}
```

to identify the record.

### The key idea

> **The button supplies the record ID → Flow receives it through an input variable.**

---

# 10. Why input variables matter

Without the Record ID, the Flow wouldn't know which record the user is working with.

Imagine:

```text id="4n6z5k"
User is viewing Opportunity A

Clicks button

Flow starts...

"Which Opportunity?"
```

The input variable solves that.

```text id="g1q9r5"
Button
  ↓
Record ID
  ↓
Flow
  ↓
Get Records
  ↓
Correct Opportunity
```

This pattern is extremely common.

---

# 11. Dynamic Actions

Now you need to put the custom action on the Lightning record page.

**Dynamic Actions** let you control which actions appear on a Lightning record page and under what conditions.

For example:

> Show "Generate Contract" only when Opportunity Stage = Closed Won.

Instead of showing the button to everyone:

```text id="q6v8c2"
Opportunity
     ↓
Stage = Closed Won?
     ↓
Show "Generate Contract"
```

This makes the interface more contextual.

---

# 12. Add the action to a Lightning record page

Using **Lightning App Builder**, you can configure the record page.

Conceptually:

```text id="s8k4v1"
Lightning App Builder
        ↓
Opportunity Record Page
        ↓
Highlights Panel / Actions
        ↓
Add Action
        ↓
Your Flow Action
```

Then configure visibility conditions if needed.

For example:

```text id="4k3n7w"
Show Action when:

Stage = Closed Won
AND
Amount > ₹50 lakh
```

Now users only see the action when it makes sense.

---

# 13. Complete button-to-Flow architecture

Put all of this together:

```text id="6c4t9p"
              OPPORTUNITY RECORD
                      │
                      ↓
              Dynamic Action
                      │
                      ↓
             "Generate Contract"
                      │
                    CLICK
                      ↓
              Autolaunched Flow
                      │
              RecordId passed in
                      ↓
                Get Records
                      ↓
              Get Opportunity
                      ↓
             Create Contract
                      ↓
                    END
```

This is a very common Salesforce pattern.

---

# 14. Scheduled-Triggered Flows

Now we switch from:

> "Run when someone clicks something."

to:

> **"Run automatically at a predetermined time."**

A **Schedule-Triggered Flow** runs according to a schedule you define.

Examples:

```text id="0h7q5b"
Every day at 8 AM
Every Monday
Every month
```

The Flow can then process records that meet your conditions.

---

# 15. When should you use a Scheduled-Triggered Flow?

Good use cases include:

### Daily cleanup

> Every night, find stale records and update them.

### Reminders

> Every morning, find overdue Tasks and notify owners.

### Renewals

> Every day, find Contracts expiring within 30 days.

### Maintenance

> Every night, update records that meet a business condition.

The key is:

> **The process is driven by time rather than a particular record change.**

---

# 16. Create a Schedule-Triggered Flow

Go to:

**Setup → Flows → New Flow**

Select:

**Schedule-Triggered Flow**

You'll configure things such as:

* Start date
* Start time
* Frequency
* Object
* Conditions

For example:

```text id="2t3n8x"
Start:
September 1, 2026
8:00 AM

Frequency:
Daily
```

Now Salesforce knows when to execute the Flow.

---

# 17. Run for every matching record

This is one of the key differences from Record-Triggered Flows.

Suppose the requirement is:

> Every day, find all Accounts where the renewal date is within 30 days and create a Task.

Your scheduled Flow can query records matching:

```text id="k5j8s2"
Renewal_Date__c <= TODAY() + 30
```

Suppose Salesforce finds:

```text id="x3v7c8"
Account A → matches
Account B → matches
Account C → doesn't match
Account D → matches
```

The Flow processes:

```text id="9h5m2v"
Account A
Account B
Account D
```

It doesn't need to run separately because each record changed.

The schedule starts the Flow, and the Flow works through the records matching its criteria.

---

# 18. Scheduled Flow example

### Requirement

> Every morning at 8 AM, find all Accounts whose contract expires within 30 days and create a renewal Task.

Architecture:

```text id="r8v6j4"
                 8:00 AM
                    ↓
          Schedule-Triggered Flow
                    ↓
               Get Records
                    ↓
       Contract End Date ≤ Today + 30
                    ↓
             Matching Accounts
                    ↓
                  Loop
                    ↓
              Create Tasks
                    ↓
                   END
```

The important idea is:

> **Schedule triggers the Flow. Get Records identifies the records to process.**

---

# 19. Schedule-triggered vs Record-triggered

This distinction is critical.

### Record-Triggered

```text id="q3m8s7"
Opportunity updated
       ↓
Flow runs
```

The **record event** causes the Flow.

### Schedule-Triggered

```text id="j8n5w4"
8:00 AM
   ↓
Flow runs
   ↓
Find matching records
```

The **clock** causes the Flow.

---

# 20. Schedule-triggered Flow vs Scheduled Path

These are easy to confuse.

### Schedule-Triggered Flow

The **entire Flow starts because of a schedule**.

```text id="7u5f1q"
8:00 AM
  ↓
Flow starts
  ↓
Find records
  ↓
Process them
```

### Scheduled Path

A **Record-Triggered Flow has already started**, and one branch/action is scheduled for later.

```text id="0u4x8y"
Opportunity Updated
       ↓
Record-Triggered Flow
       ↓
Scheduled Path
       ↓
7 days later
       ↓
Action
```

### Remember:

> **Schedule-Triggered Flow = time starts the Flow.**

> **Scheduled Path = time delays part of a Record-Triggered Flow.**

That distinction is very likely to matter in assessments.

---

# 21. Example: Scheduled Flow for overdue Tasks

Requirement:

> Every day at 9 AM, find overdue Tasks and update them.

Flow:

```text id="x8r1s5"
9:00 AM
   ↓
Schedule-Triggered Flow
   ↓
Get Records
   ↓
Due Date < Today
   ↓
Loop through Tasks
   ↓
Update Records
```

The schedule doesn't care which Task changed.

It simply says:

> "It's 9 AM. Let's inspect the data."

---

# 22. Choosing between Autolaunched and Scheduled Flows

Use this mental model:

```text id="v3s7k2"
             What causes execution?
                     │
        ┌────────────┼─────────────┐
        ↓            ↓             ↓
    Something      Record         Time
     calls it      changes
        ↓            ↓             ↓
  Autolaunched   Record-Triggered Scheduled
```

---

# 23. When should you use Autolaunched Flow (No Trigger)?

Ask:

> **"Does something else need to call this reusable process?"**

If yes, consider an Autolaunched Flow.

Examples:

```text id="1y7p4z"
Custom Button → Flow
Parent Flow → Subflow
Apex → Flow
API → Flow
```

---

# 24. When should you use Scheduled-Triggered Flow?

Ask:

> **"Should this process run based on a clock rather than a record event?"**

If yes:

```text id="2m8c5h"
Scheduled-Triggered Flow
```

Examples:

```text id="u5r2a8"
Every day
Every week
Every month
```

and then:

```text id="c7w3x1"
Find matching records
       ↓
Process them
```

---

# 25. The full picture

You've now seen several major Flow types.

```text id="5p3r9v"
                         FLOW TYPES
                             │
       ┌─────────────────────┼──────────────────────┐
       ↓                     ↓                      ↓
  Screen Flow        Record-Triggered       Autolaunched
       │                    Flow                  Flow
       │                     │                      │
   User starts          Record event          Something calls
       │                     │                      │
   Screens             Create/Update/        Button/Subflow/
   Input               Delete                Apex/API
                             │
                             │
                      Scheduled Path
                             │
                          Later action

                         +
                         
                  Scheduled-Triggered
                        Flow
                          │
                       Clock
                          │
                    Find records
                    and process them
```

---

# 26. Trailhead cheat sheet

| Objective                      | Core concept                                  |
| ------------------------------ | --------------------------------------------- |
| Autolaunched Flow (No Trigger) | Flow has no built-in trigger                  |
| Other autolaunched flows       | Triggered by another mechanism/event          |
| Candidates for Autolaunched    | Reusable/background processes                 |
| Run Autolaunched Flow          | Button, Subflow, Apex, API, etc.              |
| Custom button                  | User invokes Flow manually                    |
| Send data from button          | Pass Record ID into an input variable         |
| Dynamic Actions                | Control when actions appear on record pages   |
| Schedule-Triggered Flow        | Runs at predetermined times                   |
| Matching records               | Query/process records meeting conditions      |
| Scheduled Path                 | Delays actions inside a Record-Triggered Flow |

---

# 27. Three things you absolutely need to distinguish

### ① Autolaunched Flow

```text
No screen
No built-in trigger
Something else calls it
```

### ② Record-Triggered Flow

```text
Record event
      ↓
Flow
```

### ③ Schedule-Triggered Flow

```text
Time
 ↓
Flow
 ↓
Find matching records
```

And one more because Salesforce apparently enjoys testing human memory:

### ④ Scheduled Path

```text
Record event
     ↓
Record-Triggered Flow
     ↓
Wait until specified time
     ↓
Action
```

---

# 28. Practical examples

| Requirement                                      | Best choice                                |
| ------------------------------------------------ | ------------------------------------------ |
| User clicks "Create Contract"                    | **Autolaunched Flow + action/button**      |
| Another Flow needs reusable logic                | **Autolaunched Flow / Subflow**            |
| Account is created → create Task                 | **Record-Triggered Flow**                  |
| Opportunity becomes Closed Won → create Contract | **Record-Triggered Flow**                  |
| Every morning find overdue Cases                 | **Schedule-Triggered Flow**                |
| 7 days after Opportunity closes → send reminder  | **Record-Triggered Flow + Scheduled Path** |
| User fills out onboarding form                   | **Screen Flow**                            |

---

# 29. Final mental model

When you receive a Salesforce automation requirement, first ask:

```text id="p7q4h2"
                 WHAT STARTS IT?
                       │
        ┌──────────────┼──────────────┐
        ↓              ↓              ↓
      USER           RECORD          TIME
        ↓              ↓              ↓
   Screen Flow    Record-Triggered   Scheduled
                      Flow             Flow
        │              │              │
        │              │              │
        └──────────────┴──────────────┘
                       │
                 Need reusable
                    logic?
                       ↓
                Autolaunched Flow
```

Then ask:

> **Does the Flow need to interact with the user?**

→ **Screen Flow**

> **Does a record event start it?**

→ **Record-Triggered Flow**

> **Does a clock start it?**

→ **Schedule-Triggered Flow**

> **Does another process need to invoke reusable logic?**

→ **Autolaunched Flow**

> **Does an already-running Record-Triggered Flow need to do something later?**

→ **Scheduled Path**

That classification is the real lesson of this module. Once you can identify **what should trigger the automation**, choosing the Flow type becomes much less painful.


# Screen Flows

This unit introduces **Screen Flows**, which are one of the most useful types of Salesforce Flow because they let you build **interactive forms and guided processes**.

A Record-Triggered Flow says:

> "Something happened in Salesforce, so I'll run automatically."

A Screen Flow says:

> **"I need to ask a human for some information, then I'll continue."**

So the basic model is:

```text id="qj9m2p"
              USER
                ↓
             SCREEN
                ↓
        User enters information
                ↓
             LOGIC
                ↓
          Salesforce action
                ↓
             SCREEN
                ↓
              DONE
```

For example, you could build:

> **New Customer Onboarding Wizard**

```text id="x9y6jc"
Screen 1
Customer information
       ↓
Screen 2
Choose products
       ↓
Screen 3
Upload documents
       ↓
Create Account
       ↓
Create Contacts
       ↓
Create Tasks
```

This is essentially a custom mini-application inside Salesforce.

---

# 1. What is a Screen Flow?

A **Screen Flow** is a Flow that interacts with users through screens.

Unlike a Record-Triggered Flow, it doesn't necessarily start because a record changed.

A user can launch it from places such as:

* A button
* A Lightning page
* An Experience Cloud site
* Utility/navigation areas
* Other Salesforce interfaces

The user sees a screen and provides information.

For example:

```text id="p9uwi1"
┌─────────────────────────────┐
│ Customer Onboarding         │
│                             │
│ First Name: [___________]   │
│ Last Name:  [___________]   │
│ Email:      [___________]   │
│                             │
│             [Next]           │
└─────────────────────────────┘
```

Then Flow uses those answers.

---

# 2. Types of components you can add to screens

Screen components can broadly be divided into things that:

### Ask the user for information

Examples:

* Text
* Number
* Date
* Email
* Checkbox
* Radio Buttons
* Picklist
* Multi-Select Picklist
* Lookup

### Display information

Examples:

* Display Text
* Image
* Data Table

### Allow users to interact with Salesforce data

Examples:

* Record Fields
* Lookup
* File Upload

### Control layout

Examples:

* Sections
* Columns

The exact available components can vary with Salesforce releases and configuration, but the important idea is:

> **Some components collect input, some display information, and some organize the screen.**

---

# 3. Plan a Screen Flow before building it

Don't start by dragging random components onto the canvas.

First identify:

### 1. What is the goal?

Example:

> Create a new customer and collect their information.

### 2. What information do you need?

```text id="q1j4r2"
Name
Email
Phone
Industry
Products
Documents
```

### 3. What should the user see?

Maybe:

```text id="u4j3hh"
Screen 1 → Basic information
Screen 2 → Product selection
Screen 3 → Documents
```

### 4. What should happen afterward?

```text id="b2c8jz"
Create Account
Create Contact
Create Tasks
```

### 5. What validation is needed?

For example:

> Email must be valid.

> Phone is required.

> At least one product must be selected.

---

# 4. Example planning document

Suppose the requirement is:

> Build a flow that allows a sales rep to create a new Account.

Plan:

```text id="3c7u5y"
START
  ↓
SCREEN 1
Account Name
Industry
Phone
Website
  ↓
SCREEN 2
Select Account Type
  ↓
SCREEN 3
Review information
  ↓
CREATE ACCOUNT
  ↓
DISPLAY SUCCESS MESSAGE
```

That's much easier to build than trying to improvise the entire thing inside Flow Builder.

---

# 5. Build a simple Screen Flow

Go to:

**Setup → Flows → New Flow**

Choose:

**Screen Flow**

You should see:

```text id="f5b5k3"
Start
```

Add a **Screen** element.

Then configure the screen.

For example:

```text id="m8e6g1"
Screen Label:
Customer Information
```

Add components:

```text id="w0s9yq"
Text → First Name
Text → Last Name
Email → Email
Phone → Phone
```

Then connect:

```text id="9x3p3g"
Start
  ↓
Screen
  ↓
End
```

Save and activate the Flow.

When the user runs it:

```text id="7kgm0q"
Screen appears
     ↓
User enters information
     ↓
Clicks Next
     ↓
Flow continues
```

---

# 6. Simple screen components

Suppose you need to ask:

> What is the customer's name?

Use a **Text** component.

```text id="y2x8cu"
Customer Name:
[________________]
```

For:

> How many employees?

Use **Number**.

```text id="v6t3r9"
Number of Employees:
[________]
```

For:

> Customer's expected start date?

Use **Date**.

```text id="v6s8hf"
Start Date:
[ 01/09/2026 ]
```

For:

> Customer email?

Use **Email**.

These components collect values that the Flow can use later.

---

# 7. Flow screen components create resources

This is important.

When you add a component to a Screen, the user's response needs to be stored somewhere.

For example:

```text id="a7s4n3"
Screen
  ↓
Text Input
  ↓
Resource
  ↓
CustomerName
```

Then later:

```text id="n7l3bw"
Create Account
Name = {!CustomerName}
```

The screen is collecting the data, while the resource stores it.

---

# 8. Add guiding information

Sometimes users need instructions.

Use **Display Text**.

Example:

```text id="m6h5d8"
Customer Information

Please enter the customer's legal business name.
Make sure the information matches the official
company documentation.
```

This doesn't ask the user for anything.

It simply provides information.

So:

> **Input component = collect information**

> **Display Text = explain information**

---

# 9. Multiple-choice questions

You can give users predefined choices.

For example:

> What type of customer is this?

```text id="w4f0g2"
○ Enterprise
○ Mid-Market
○ Small Business
○ Individual
```

Common components for this include:

* Radio Buttons
* Picklists
* Choice-based components

---

# 10. Manually create choices

Suppose you use a Radio Buttons component.

You can manually create:

```text id="j4qz2x"
Choice 1:
Enterprise

Choice 2:
Mid-Market

Choice 3:
Small Business
```

The user sees:

```text id="2nq3pl"
Customer Type

○ Enterprise
○ Mid-Market
○ Small Business
```

You define the choices yourself.

This is appropriate when the options are relatively fixed.

---

# 11. Multiple-choice questions with more than one answer

Sometimes you need:

> "Which products are the customer interested in?"

The user might select:

```text id="u2c0t1"
☑ CRM
☑ Marketing
☐ Commerce
☑ Service
```

This requires a **multi-select** component.

The key difference:

### Single selection

```text id="77x5o8"
○ Option A
○ Option B
○ Option C
```

Only one.

### Multiple selection

```text id="9u4e6v"
☑ Option A
☑ Option B
☐ Option C
```

Several can be selected.

---

# 12. Populate choices from a Salesforce field

You don't always want to manually type choices.

Suppose Account has this picklist:

```text id="8v6h5z"
Type

Prospect
Customer
Partner
Distributor
```

You can use those existing values in your Screen Flow.

This means the Flow gets choices from the Salesforce field.

Conceptually:

```text id="w5q6j7"
Salesforce Picklist
       ↓
Flow Screen
       ↓
Prospect
Customer
Partner
Distributor
```

### Why is this useful?

Because you avoid maintaining the same options twice.

If the picklist changes, your Flow can use the updated choices.

---

# 13. Populate choices from filtered records

This is more powerful.

Suppose you want users to select an Account Manager.

You don't want:

```text id="t5i2zq"
Every Salesforce User
```

You only want:

> Users whose department is Sales.

You can use a **Record Choice Set** with filters.

Conceptually:

```text id="m7a4ps"
Salesforce Users
       ↓
Filter:
Department = Sales
       ↓
Only matching users
       ↓
Flow screen
```

The user sees only the relevant records.

---

# 14. Record Choice Set

A **Record Choice Set** creates choices from Salesforce records.

Example:

> Select an Account.

Flow can query Accounts:

```text id="1a7gqv"
Accounts
├── Acme
├── Salesforce
├── Microsoft
└── Google
```

and display:

```text id="c7v4hj"
Select Account:

○ Acme
○ Salesforce
○ Microsoft
○ Google
```

You can also filter the records.

Example:

```text id="x2g1m8"
Industry = Technology
```

Then only Technology Accounts appear.

---

# 15. Data Table

Sometimes a simple choice isn't enough.

Suppose you ask:

> "Which Contact should we select?"

Displaying only:

```text id="1kq8ac"
○ Rahul
○ Priya
○ Daniel
```

isn't very helpful.

A **Data Table** can show more information:

```text id="2a5y9v"
☐ Name       Email              Account
────────────────────────────────────────
☐ Rahul      rahul@...          Acme
☐ Priya      priya@...          Salesforce
☐ Daniel     daniel@...         Microsoft
```

Now the user can make an informed choice.

---

# 16. Why use a Data Table?

Use it when users need to compare multiple fields before selecting a record.

For example:

> Select the correct Opportunity.

Instead of:

```text id="e9e5qz"
○ Enterprise Deal
○ Enterprise Deal
○ Enterprise Deal
```

you can show:

```text id="b5l1k3"
☐ Opportunity       Account       Amount       Stage
────────────────────────────────────────────────────
☐ Enterprise Deal   Acme          ₹50L         Proposal
☐ Expansion Deal    XYZ           ₹80L         Negotiation
```

Much better.

---

# 17. Place record fields directly on a screen

Flow can display fields from a Salesforce record directly on a Screen.

Suppose you've retrieved an Account:

```text id="6q9p5f"
AccountRecord
```

You can display fields such as:

```text id="q9j7n0"
Account Name
Industry
Phone
Website
```

The user can interact with those fields depending on how the component is configured.

This can make Screen Flows feel more like Salesforce pages rather than homemade forms.

---

# 18. Lookup fields on a screen

A **Lookup** component allows users to search for and select a Salesforce record.

Example:

> Select the Account.

The user sees something like:

```text id="qz4l5v"
Account
[ Search Accounts...       ]
```

They can type:

```text id="e6p4z1"
Acme
```

and select the appropriate Account.

This is much better than asking users to type Salesforce Record IDs, which would be a spectacularly hostile user experience.

---

# 19. File Upload

Screen Flows can allow users to upload files.

For example:

> Upload the signed contract.

The screen might contain:

```text id="3a4v0q"
Upload Contract

[ Choose File ]

No file selected
```

After upload, Flow can work with the uploaded file information.

Typical use cases:

* Identity documents
* Contracts
* Invoices
* Proof of address
* Customer forms
* Supporting documents

---

# 20. Screen footer buttons

Screen Flows can have navigation buttons in the footer.

Common buttons include:

* **Next**
* **Previous**
* **Pause**
* **Finish**

Conceptually:

```text id="e8o4na"
┌─────────────────────────────┐
│                             │
│       Screen Content        │
│                             │
├─────────────────────────────┤
│ [Previous]       [Next]     │
└─────────────────────────────┘
```

You can configure which buttons are available.

---

## Example

First screen:

```text id="x7n7ml"
[Next]
```

Second screen:

```text id="o6e7r3"
[Previous]    [Next]
```

Final screen:

```text id="r9y5f6"
[Previous]    [Finish]
```

This creates a guided wizard experience.

---

# 21. Sections and columns

A Screen doesn't have to be one giant vertical pile of fields.

You can divide it into **Sections** and **Columns**.

For example:

```text id="d0u9te"
Customer Information

┌──────────────────┬──────────────────┐
│ First Name       │ Last Name        │
│ [___________]    │ [___________]    │
│                  │                  │
│ Email            │ Phone            │
│ [___________]    │ [___________]    │
└──────────────────┴──────────────────┘
```

This improves readability.

---

# 22. Why use sections?

Suppose your screen contains:

```text id="2x6c0p"
Customer Information
Billing Information
Shipping Information
Product Information
Additional Notes
```

Instead of throwing all of that into one giant screen, divide it:

```text id="8r8vyo"
SECTION
Customer Information
     ↓
SECTION
Billing Information
     ↓
SECTION
Shipping Information
```

Users can understand what they're filling out.

---

# 23. Conditional visibility

This is a very useful Screen Flow feature.

You can configure a screen component to appear **only when certain conditions are true**.

Example:

Question:

> Is the customer a business?

```text id="l4v7hm"
○ Yes
○ No
```

If the user chooses **Yes**, show:

```text id="q3w8su"
Company Registration Number:
[____________]
```

If they choose **No**, don't show it.

Conceptually:

```text id="j2c7gi"
Is Business?
   │
   ├── Yes → Show Company Number
   │
   └── No  → Hide Company Number
```

This is called **conditional visibility**.

---

# 24. Why conditional visibility matters

It makes forms:

* Less cluttered
* Easier to understand
* Faster to complete
* More relevant to the user

Instead of showing 30 questions to everyone, you can reveal only the questions that matter.

This is especially useful for complex business processes.

---

# 25. Input validation

A Screen Flow shouldn't blindly accept whatever users type.

You can configure components to accept only valid input.

Examples:

### Required field

```text id="4m0tgy"
Name: [___________] *
```

User cannot continue without entering it.

---

### Number limits

For example:

```text id="k2y3b5"
Employee Count
Minimum: 1
Maximum: 100000
```

---

### Email validation

An Email component can ensure the entered value follows an email format.

```text id="8m4g2x"
Email:
[rahul@example.com]
```

An invalid value can be rejected.

---

### Custom validation

You can also use validation formulas.

For example:

> Customer age must be at least 18.

Conceptually:

```text id="8uxz9m"
Age >= 18
```

If the condition isn't satisfied, show an error message.

---

# 26. Example: Build a complete customer onboarding Screen Flow

Let's combine the concepts.

### Requirement

> Build a Flow for sales reps to onboard a customer.

The Flow should:

1. Collect customer information.
2. Ask what products they want.
3. Allow selection of an existing Account.
4. Upload the signed contract.
5. Show additional information only for enterprise customers.
6. Validate required information.
7. Create the necessary records.

---

## Screen 1: Customer information

```text id="e7z4l0"
CUSTOMER INFORMATION

First Name     [___________]
Last Name      [___________]

Email          [___________]
Phone          [___________]

Customer Type  [ Enterprise ▼ ]

                  [Next]
```

Components:

* Text
* Email
* Phone
* Picklist

---

# 27. Screen 2: Product selection

```text id="b7s2qp"
PRODUCTS

Which products are you interested in?

☑ CRM
☐ Marketing
☑ Service
☐ Commerce

                  [Previous] [Next]
```

Use a multi-select component.

Choices could come from:

* Manually created choices
* A picklist
* Records

---

# 28. Screen 3: Account selection

```text id="u8s8ye"
SELECT ACCOUNT

Account:
[ Search Accounts... ]

                  [Previous] [Next]
```

Use a **Lookup** component.

---

# 29. Conditional field

If:

```text id="v9j0k4"
Customer Type = Enterprise
```

show:

```text id="1p6zqi"
Enterprise Contract Value:
[____________]
```

Otherwise, hide it.

So:

```text id="g6u5s2"
Customer Type
      ↓
Enterprise?
   /       \
 YES        NO
  ↓          ↓
Show field  Hide field
```

---

# 30. Screen 4: Upload contract

```text id="x8s4v6"
DOCUMENTS

Please upload the signed contract.

[ Choose File ]

                  [Previous] [Next]
```

Use **File Upload**.

---

# 31. Screen 5: Review

You could display the collected information:

```text id="9k7s2r"
REVIEW

Customer: Rahul Sharma
Email: rahul@example.com
Type: Enterprise
Account: Acme Corporation

Products:
CRM
Service

Contract: Uploaded

        [Previous] [Finish]
```

Then Flow performs the required Salesforce actions.

---

# 32. Complete Screen Flow architecture

The final Flow might look like:

```text id="4uk3zv"
START
  ↓
SCREEN
Customer Information
  ↓
SCREEN
Product Selection
  ↓
SCREEN
Account Lookup
  ↓
SCREEN
Enterprise Information
  ↓
SCREEN
File Upload
  ↓
SCREEN
Review
  ↓
CREATE RECORDS
  ↓
DISPLAY SUCCESS
  ↓
END
```

With conditional visibility inside the screens:

```text id="g4s0bo"
Enterprise?
   ↓
YES
   ↓
Show Enterprise Fields
```

And validation throughout:

```text id="f5p9m3"
Email valid?
Required fields completed?
Valid selections?
     ↓
YES
     ↓
Next
```

---

# 33. Important distinction: Screen Flow vs Record-Triggered Flow

This is worth memorizing.

### Record-Triggered Flow

```text id="q3w7xn"
Record changes
      ↓
Flow automatically runs
```

No user interaction is required.

### Screen Flow

```text id="2u0r6k"
User launches Flow
      ↓
Screen
      ↓
User provides input
      ↓
Flow continues
```

User interaction is central.

---

# 34. The different ways choices can be populated

This objective has several similar-looking concepts, so keep them separate.

### Manually created choices

You define them yourself:

```text id="y1c4d9"
Enterprise
Small Business
Individual
```

### From a Salesforce field

Use existing picklist values:

```text id="x8h3sa"
Account.Type
     ↓
Flow Choices
```

### From records

Use Salesforce records:

```text id="7y9tq2"
Account records
     ↓
Filter
     ↓
Flow Choices
```

### Data Table

Show richer record information before the user chooses:

```text id="e1q8mo"
Name | Industry | Owner | Phone
```

That's the hierarchy to remember.

---

# 35. The important Screen Flow components

| Requirement              | Component / feature      |
| ------------------------ | ------------------------ |
| Ask for text             | Text                     |
| Ask for number           | Number                   |
| Ask for date             | Date                     |
| Ask for email            | Email                    |
| Explain something        | Display Text             |
| One answer from choices  | Radio Buttons / Picklist |
| Multiple answers         | Multi-select component   |
| Existing picklist values | Picklist Choice Set      |
| Choices from records     | Record Choice Set        |
| Show record details      | Data Table               |
| Search/select record     | Lookup                   |
| Upload document          | File Upload              |
| Organize screen          | Section / Columns        |
| Show only when needed    | Conditional Visibility   |
| Prevent invalid data     | Input Validation         |
| Control navigation       | Footer Buttons           |

---

# 36. The mental model for Screen Flows

When designing one, think:

```text id="v2wqz8"
            USER NEEDS TO DO SOMETHING
                       ↓
                 SCREEN 1
              Collect information
                       ↓
                DECISION/LOGIC
                       ↓
                 SCREEN 2
             Ask relevant questions
                       ↓
              CONDITIONAL VISIBILITY
                       ↓
                 SCREEN 3
              Review / confirm
                       ↓
              SALESFORCE ACTIONS
                       ↓
                    DONE
```

The design principle is:

> **Ask only what you need, show only what is relevant, validate what users enter, then use their answers to perform Salesforce actions.**

---

# 37. What Trailhead is really testing

The objectives look like 15 separate things, but they're really testing **four skills**.

### Skill 1: Build a form

```text
Screen
+ Input components
+ Sections
+ Columns
```

### Skill 2: Give users choices

```text
Manual Choices
Picklist Choice Set
Record Choice Set
Data Table
Lookup
```

### Skill 3: Control the user experience

```text
Conditional Visibility
Validation
Footer Buttons
```

### Skill 4: Connect user input to Salesforce

```text
Screen Input
      ↓
Variables
      ↓
Flow Logic
      ↓
Create / Update Records
```

---

# 38. Exam cheat sheet

Memorize these:

> **Screen Flow = interactive Flow that collects user input.**

> **Display Text = gives instructions/information.**

> **Choice = lets users select predefined options.**

> **Multi-select = allows multiple choices.**

> **Picklist Choice Set = choices from a Salesforce picklist.**

> **Record Choice Set = choices from Salesforce records.**

> **Data Table = displays multiple records and fields for informed selection.**

> **Lookup = lets users search for and select a Salesforce record.**

> **File Upload = lets users upload files.**

> **Conditional Visibility = shows a component only when conditions are met.**

> **Validation = prevents invalid input.**

> **Sections/Columns = organize the screen layout.**

> **Footer Buttons = control navigation through the Flow.**

---

## The whole unit in one diagram

```text id="s9n2lk"
                    SCREEN FLOW
                        │
                        ↓
                    USER INPUT
                        │
          ┌─────────────┼─────────────┐
          ↓             ↓             ↓
       Simple        Choices       Records
       Inputs           │             │
          │       ┌─────┼─────┐       │
          │       ↓     ↓     ↓       ↓
          │     Manual Picklist Record Lookup
          │                    Set     │
          │                          Data Table
          │
          └─────────────┬─────────────┘
                        ↓
               Conditional Visibility
                        ↓
                   Validation
                        ↓
                    Variables
                        ↓
                 Flow Logic
                        ↓
               Salesforce Actions
                        ↓
                      END
```

The most important thing to understand is that **Screen Flow is not merely a form builder**. It's a way of creating a guided business process where the user supplies information at specific points, and Flow uses that information to make decisions and manipulate Salesforce data.

That makes the previous units fit together nicely:

**Record-Triggered Flow:** *"The record changed, so I'll act."*

**Screen Flow:** *"The user needs to do something, so I'll guide them."*

**Flow Builder Logic:** *"Based on what happened or what the user entered, here's what happens next."*

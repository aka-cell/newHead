
This unit is about **Schema Builder**, which is basically Salesforce giving you a visual map of your database so you can stop imagining object relationships in your head like some sort of underpaid architect.

# 1. 🧠 What is Schema Builder?

**Schema Builder is a visual tool in Salesforce that lets you see your objects, fields, and relationships on one screen.**

Instead of navigating through:

> Object Manager → Object → Fields → Relationships → another object → existential crisis

you can see the structure visually.

For example:

```text
┌──────────────┐
│   Account    │
├──────────────┤
│ Name         │
│ Industry     │
│ Phone        │
└──────┬───────┘
       │
       │ Lookup
       ↓
┌──────────────┐
│   Contact    │
├──────────────┤
│ Name         │
│ Email        │
│ Phone        │
└──────────────┘
```

This is called your **schema**.

### Simple definition

> **Schema = the blueprint/structure of your Salesforce data.**

It shows:

* What objects exist
* What fields they have
* How objects are connected

---

# 2. 🎯 Why use Schema Builder?

The biggest advantage is **visual understanding**.

Imagine a company has:

```text
Account
   ↓
Contact
   ↓
Opportunity
   ↓
Product
```

With dozens of fields and relationships, trying to understand all that by reading individual object pages gets unpleasant very quickly.

Schema Builder lets you see it all together.

### Main advantages

#### 👀 1. See your data model visually

You can immediately understand:

> Which objects exist?

> Which objects are related?

> What fields belong to each object?

---

#### 🔗 2. Understand relationships

You can see connections such as:

```text
Account ───── Contact
   │
   └──────── Opportunity
```

This makes it much easier to understand how Salesforce data is connected.

---

#### 🏗️ 3. Design before building

Suppose your company wants to create a system for managing vehicles.

You might first design:

```text
Customer
   │
   ↓
Vehicle
   │
   ↓
Service Appointment
```

You can use Schema Builder to visualize the design before creating everything.

---

#### ⚡ 4. Create objects and fields

Schema Builder isn't just for looking.

You can also use it to create:

* Custom objects
* Custom fields
* Relationships

So it's both a **visualization tool and a data-modeling tool**.

---

# 3. 🧠 What does "data modeling" mean?

This phrase sounds more complicated than it is.

**Data modeling = deciding how your information should be organized and connected.**

For example, you're building Salesforce for a school.

You need:

```text
Student
Course
Teacher
Enrollment
```

Then you decide:

```text
Student ──→ Enrollment ←── Course

Teacher ──→ Course
```

You're deciding:

> What information should I store?

> Where should I store it?

> How should different pieces of information connect?

That's **data modeling**.

Schema Builder lets you see this model visually.

---

# 4. 🛠️ How to Open Schema Builder

In Salesforce:

### Step 1

Click the **Gear icon ⚙️**.

### Step 2

Click:

**Setup**

### Step 3

In the Quick Find box, search:

**Schema Builder**

### Step 4

Click **Schema Builder**.

You'll see a canvas where Salesforce can display objects and their relationships.

---

# 5. 🧩 Using Schema Builder to Create a Schema

Suppose the requirement is:

> Create a schema for a simple sales system.

You need:

```text
Account
Contact
Opportunity
```

with relationships between them.

### Step 1: Open Schema Builder

Go to:

**Setup → Schema Builder**

You'll see the canvas.

---

### Step 2: Choose objects to display

On the left side, you can search/select objects.

Add:

* Account
* Contact
* Opportunity

They appear on the canvas.

Something like:

```text
┌────────────┐
│  Account   │
│            │
│ Name       │
│ Industry   │
└────────────┘

┌────────────┐
│  Contact   │
│            │
│ Name       │
│ Email      │
└────────────┘

┌──────────────┐
│ Opportunity  │
│              │
│ Name         │
│ Amount       │
│ Stage        │
└──────────────┘
```

---

### Step 3: Look at relationships

Schema Builder displays relationship lines between related objects.

For example:

```text
Account
   │
   │
   ↓
Contact
```

and:

```text
Account
   │
   ↓
Opportunity
```

Now you can visually understand the model.

---

# 6. 🏗️ Creating a Custom Object in Schema Builder

This is one of your learning objectives.

Suppose Salesforce already has:

```text
Account
Contact
Opportunity
```

but your company also wants to track **Vehicles**.

You can create a custom object.

### Step 1

Open:

**Setup → Schema Builder**

### Step 2

Look for the option to create an object.

Select:

**Add Object**

### Step 3

Enter the object information.

For example:

```text
Label: Vehicle
Plural Label: Vehicles
Object Name: Vehicle
```

### Step 4

Configure the available object options.

For example, whether you want:

* Reports
* Search
* Activities

### Step 5

Save/create the object.

The new object appears on your schema.

```text
┌──────────────┐
│   Vehicle    │
├──────────────┤
│ Name         │
│ ...          │
└──────────────┘
```

Now you've added a custom object to your data model.

---

# 7. 🧩 Creating a Custom Field in Schema Builder

Suppose your Vehicle object needs to store its price.

You need:

```text
Vehicle
   ↓
Price
```

### Step 1

Find your **Vehicle** object in Schema Builder.

### Step 2

Choose the option to add a field.

### Step 3

Select the field type.

Since we're storing money:

**Currency**

### Step 4

Give it a label:

```text
Field Label: Price
```

### Step 5

Configure any required field settings.

For example:

```text
Decimal Places: 2
```

### Step 6

Save.

Your schema now shows:

```text
┌──────────────────┐
│     Vehicle      │
├──────────────────┤
│ Name             │
│ Price            │
└──────────────────┘
```

You've just added a custom field.

---

# 8. 🌍 Real-World Example

Imagine you're building Salesforce for a **car dealership**.

The dealership wants to track:

* Customers
* Cars
* Sales

You could model it like this:

```text
                 ┌──────────────┐
                 │   Account    │
                 │  Customer    │
                 └──────┬───────┘
                        │
                        │
                 ┌──────▼───────┐
                 │    Vehicle   │
                 │              │
                 │ Model        │
                 │ Price        │
                 │ VIN          │
                 │ Available    │
                 └──────────────┘
```

You might create a custom **Vehicle** object.

Then add fields:

| Field     | Type     |
| --------- | -------- |
| Model     | Text     |
| Price     | Currency |
| VIN       | Text     |
| Year      | Number   |
| Available | Checkbox |
| Fuel Type | Picklist |

Schema Builder gives you a visual representation of this design.

Instead of thinking:

> "Wait, which object did I put the VIN field on?"

you can actually see the structure.

---

# 9. 🧠 Schema Builder vs Object Manager

This distinction is useful.

### Object Manager

Best when you're working deeply with **one specific object**.

Example:

> "I need to change the Account object's fields."

You go:

```text
Object Manager
     ↓
Account
     ↓
Fields & Relationships
```

### Schema Builder

Best when you want to understand or modify the **overall data model**.

Example:

> "How are Account, Contact, Opportunity, and Vehicle connected?"

You use:

```text
Schema Builder
     ↓
See multiple objects
     ↓
See fields
     ↓
See relationships
```

### Easy memory trick

> **Object Manager = zoom in**

> **Schema Builder = zoom out**

---

# 10. 🧪 What You Should Be Able to Do After This Unit

If Trailhead gives you a requirement like:

> "Create a schema containing Account, Contact, and a custom Vehicle object."

You should think:

```text
1. Open Schema Builder
          ↓
2. Add/display Account
          ↓
3. Add/display Contact
          ↓
4. Create Vehicle custom object
          ↓
5. Add Vehicle fields
          ↓
6. Create necessary relationships
          ↓
7. Arrange the schema so it's easy to understand
```

The important part isn't merely clicking buttons.

You're learning to think:

> **What data does the business have, and how should that data be connected?**

---

# ⚠️ One Important Distinction

Don't confuse:

**Schema Builder** with **actual data records**.

Schema Builder shows the **structure**, not the actual customer data.

For example:

Schema Builder shows:

```text
Account
 ├── Name
 ├── Industry
 └── Phone
```

It does **not** show:

```text
Tesla
Microsoft
Amazon
```

Those are actual **records**.

Think:

> **Schema Builder = blueprint of the house**

> **Records = people and furniture actually inside the house**

---

# 🧠 Final Mental Model

```text
                    SCHEMA
                      │
          ┌───────────┼───────────┐
          ↓           ↓           ↓
       Object       Object      Object
          │           │           │
          ↓           ↓           ↓
       Fields       Fields      Fields
          │
          └──── Relationships ────┘
```

And Schema Builder lets you **see and build that structure visually**.

### The three things to remember

**Schema Builder**

> Visual tool for viewing and designing Salesforce objects, fields, and relationships.

**Custom Object**

> A new object you create for business-specific information.

**Custom Field**

> A new field you add to an object to store a specific type of information.

### One-line takeaway

> **Schema Builder is Salesforce's visual blueprint tool: use it to see how objects, fields, and relationships fit together, and to create custom objects and fields as part of that model.**

This unit is about **Accounts and Contacts**, two of the most fundamental Salesforce objects. If Salesforce were a small business, Accounts would be the companies it deals with, and Contacts would be the actual humans trapped inside those companies.

# 1. 🏢 What is a Business Account?

A **Business Account** represents a **company or organization** that your business interacts with.

Examples:

- Microsoft
- Tata Motors
- Infosys
- Amazon
- A local hospital
- A university

So if your company sells software to Infosys, you'd create:

```text id="7v4q7m"
ACCOUNT
────────────────
Name: Infosys
Industry: Technology
Phone: 123456789
Website: infosys.com
```

The Account stores information **about the organization itself**.

### Simple definition

> **Business Account = the company/organization you're doing business with.**

---

# 2. 👤 What is a Contact?

A **Contact** represents an **individual person** associated with an Account.

For example, suppose:

```text id="iqf6hi"
Account:
Infosys
```

People who work there might be:

```text id="70k2oj"
Contacts:
├── Rahul Sharma
├── Priya Patel
└── Arjun Mehta
```

Each Contact stores information about the individual:

```text id="f4qj6r"
CONTACT
────────────────
Name: Rahul Sharma
Title: IT Manager
Email: rahul@example.com
Phone: +91 98765 43210
Account: Infosys
```

### Simple definition

> **Contact = a person who is associated with a business account.**

---

# 3. 🔗 How are Accounts and Contacts Related?

This is the key concept.

A **Business Account can have multiple Contacts**.

For example:

```text id="m0f3xb"
                 INFOSYS
               Account
                  │
       ┌──────────┼──────────┐
       ↓          ↓          ↓
     Rahul      Priya      Arjun
    Contact    Contact     Contact
```

So:

**Account = company**

**Contacts = people at that company**

### Real-world example

Imagine you're a Salesforce salesperson selling software to Tata Motors.

You create:

**Account**

> Tata Motors

Then you might create Contacts:

> Amit → Sales Director  
> Neha → IT Manager  
> Raj → Procurement Manager

All three Contacts are associated with the same Account:

```text id="n7i0m3"
Tata Motors
     │
     ├── Amit
     ├── Neha
     └── Raj
```

Now when you open the Tata Motors Account, Salesforce can show you the associated people.

This is useful because your sales team doesn't just need to know **which company** is buying. They need to know **who at that company they're actually talking to**.

---

# 4. 👤 What is a Person Account?

Now Salesforce throws another type of Account at you because apparently one wasn't enough.

A **Person Account** represents an **individual person who is your customer**, rather than a company.

### Business Account

Represents:

> **A company**

Example:

```text
Infosys
```

### Person Account

Represents:

> **An individual person**

Example:

```text
Rahul Sharma
```

---

# 5. 🆚 Business Account vs Person Account

| Business Account | Person Account |
|---|---|
| Represents an organization | Represents an individual |
| Can have associated Contacts | Represents the person directly |
| Example: Microsoft | Example: Rahul Sharma |
| Used for B2B relationships | Commonly used for B2C relationships |

### Easy way to remember

```text id="tqg7r2"
B2B
Business → Company
             ↓
          Contacts
             ↓
           People


B2C
Business → Individual Customer
             ↓
        Person Account
```

---

# 6. 🌍 Real-World Person Account Example

Suppose you're a company selling expensive bicycles directly to consumers.

Your customers are individuals:

```text id="zq8z90"
Rahul Sharma
Priya Patel
Arjun Mehta
```

You don't necessarily need:

```text
Account: Rahul's Company
Contact: Rahul
```

because Rahul himself is the customer.

A **Person Account** can represent him directly.

So:

```text id="0thm4k"
Person Account
────────────────
Name: Rahul Sharma
Email: rahul@example.com
Phone: +91 98765 43210
```

This is especially useful for **business-to-consumer (B2C)** scenarios.

---

# 7. 🧠 Business Account + Contact vs Person Account

This distinction is extremely important.

### Scenario A: You're selling to a company

Customer:

> Microsoft

Contact person:

> Sarah, IT Director

Use:

```text id="m9g0bx"
Business Account
      ↓
Microsoft
      ↓
Contact
      ↓
Sarah
```

### Scenario B: You're selling directly to a person

Customer:

> Rahul Sharma

Use:

```text id="7u1qj0"
Person Account
      ↓
Rahul Sharma
```

### Mental shortcut

Ask:

> **"Is my customer a company or an individual?"**

**Company → Business Account**

**Individual → Person Account**

---

# 8. 🛠️ How to Add a Business Account

Now let's do the actual Salesforce operation.

Suppose you're adding:

> **ABC Technologies**

### Step 1

Go to the **Accounts** tab.

If you don't see it, use the App Launcher or navigation menu to find Accounts.

### Step 2

Click:

**New**

You'll get the New Account form.

### Step 3

Enter the account information.

For example:

```text id="l99h1t"
Account Name: ABC Technologies
Industry: Technology
Phone: +91 9876543210
Website: https://abc.com
```

The exact fields available depend on your Salesforce setup.

### Step 4

Click:

**Save**

Now you have:

```text id="uw5jkd"
ACCOUNT
ABC Technologies
```

---

# 9. 🛠️ How to Add an Associated Contact

Now suppose you want to add:

> **Rahul Sharma**

as a person who works at ABC Technologies.

### Step 1

Open the **ABC Technologies Account**.

### Step 2

Find the **Contacts** related list.

You'll see something similar to:

```text id="k5s5o0"
Contacts
────────────────────────
No contacts yet
```

### Step 3

Click:

**New Contact**

### Step 4

Enter the person's information.

For example:

```text id="8ghs3c"
First Name: Rahul
Last Name: Sharma
Title: IT Manager
Email: rahul@example.com
Phone: +91 9876543210
```

Because you're creating the Contact from the Account, Salesforce can associate the Contact with:

> ABC Technologies

### Step 5

Click:

**Save**

Now your structure looks like:

```text id="8ytxmf"
ABC Technologies
      │
      └── Rahul Sharma
          IT Manager
```

---

# 10. 🧪 What You Should See Afterwards

When you open **ABC Technologies**, the Account page might contain a Contacts related list:

```text id="z3c2wl"
ABC Technologies

Contacts
────────────────────────────────
Rahul Sharma
IT Manager
rahul@example.com
```

You can then add more Contacts:

```text id="4ofh3w"
ABC Technologies
       │
       ├── Rahul Sharma
       ├── Priya Patel
       └── Arjun Mehta
```

This gives your sales/support team a complete view of the organization and its people.

---

# 11. 🎯 Why Do We Separate Accounts and Contacts?

You might wonder:

> "Why not just put the person's name inside the company record?"

Because one company can have **many people**.

Imagine Microsoft has:

- CEO
- IT Manager
- Procurement Manager
- Finance Manager
- Sales Director

If you put all those people into one Account record, things get messy very quickly.

Instead:

```text id="0knjhm"
                 Microsoft
                  Account
                     │
       ┌─────────────┼─────────────┐
       ↓             ↓             ↓
    Contact       Contact       Contact
      Sarah         David         Priya
```

Each person gets their own Contact record.

That means each person can have their own:

- Name
- Email
- Phone
- Job title
- Activities
- Notes
- Other relevant information

Much cleaner.

---

# 12. ⚠️ Important Concept: One Account, Many Contacts

The relationship you're mainly learning here is:

> **One Business Account → Many Contacts**

For example:

```text id="8slj1v"
       Account
       Amazon
          │
    ┌─────┼─────┐
    ↓     ↓     ↓
 Contact Contact Contact
   A       B       C
```

This is why Accounts are so useful for B2B businesses.

You can look at the company as a whole while still tracking every important person associated with it.

---

# 🧠 The Mental Model

Think of it like an organization chart:

```text id="fnyg6c"
                    ACCOUNT
                  "Tata Motors"
                       │
           ┌───────────┼───────────┐
           ↓           ↓           ↓
        CONTACT     CONTACT     CONTACT
          Amit        Neha         Raj
       Director     IT Manager   Procurement
```

And Person Accounts are different:

```text id="4h6u3w"
             PERSON ACCOUNT
              "Rahul Sharma"
                    │
                    ↓
              Individual
               customer
```

### Remember these four things:

**Business Account**
> Represents a company or organization.

**Contact**
> Represents a person associated with a Business Account.

**Person Account**
> Represents an individual customer.

**Account → Contacts**
> One Business Account can have multiple Contacts.

### One-line takeaway

> **For B2B, use a Business Account for the company and Contacts for the people working there. For B2C, a Person Account can represent the individual customer directly.**

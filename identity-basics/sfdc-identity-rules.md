
This module goes one step deeper into **Salesforce Identity**.

The previous module was mostly:

> "What is Salesforce Identity and what tools does it provide?"

This one is:

> **"Who actually benefits from those identity features, and how?"**

There are basically **two groups** to think about:

```text id="e7r4k2"
                 Salesforce Identity
                        │
             ┌──────────┴──────────┐
             ↓                     ↓
        EMPLOYEES             CUSTOMERS /
                              PARTNERS
```

And some features benefit **both**.

---

# 1. 👨‍💼 How Employees Benefit

Employees are the people **inside your company** who use Salesforce and other business applications.

For them, Salesforce Identity can make logging in **easier, faster, and more secure**.

The major benefits are:

* Single Sign-On (SSO)
* Centralized access
* Easier onboarding
* Easier offboarding
* Better security
* Fewer passwords

---

# 2. 🔑 Employee Benefit: Single Sign-On

Suppose your company uses:

```text id="r6y5n3"
Salesforce
Microsoft 365
Slack
HR System
Expense System
```

Without SSO:

```text id="b7f2x4"
Salesforce → Password
Slack      → Password
HR System  → Password
Expense    → Password
```

Five applications, five opportunities to forget a password.

With SSO:

```text id="j9c4w7"
Company Identity Provider
          ↓
       One Login
          ↓
 ┌────────┼─────────┐
 ↓        ↓         ↓
Salesforce Slack    HR
```

Employees authenticate through the organization's identity system and can access applications they're authorized to use.

### Why employees like this

> **Fewer passwords + fewer login screens = less friction.**

---

# 3. 🛡️ Employee Benefit: Better Security

Identity management isn't just about convenience.

Administrators can apply consistent authentication policies.

For example:

```text id="s5q7k1"
Employee
   ↓
Company Identity Provider
   ↓
Authentication requirements
   ↓
Salesforce
```

The company can centralize security controls instead of relying on every employee to manage access separately.

---

# 4. 🚪 Employee Onboarding and Offboarding

Imagine a new employee joins:

> Priya

She needs access to:

* Salesforce
* Email
* Slack
* HR system

Identity management can make provisioning and access management more organized.

When she leaves:

```text id="z6p3q9"
Employee leaves
      ↓
Disable identity
      ↓
Access to connected apps
      ↓
Blocked
```

This is especially useful for administrators.

You don't want an employee who left six months ago still wandering around your Salesforce org because nobody remembered to disable their account.

---

# 5. 👥 Now Think About Customers and Partners

Employees aren't the only people who might need Salesforce-connected access.

A business might have:

### Customers

People who buy your products or services.

### Partners

Other businesses or individuals who work with your organization.

For example:

```text id="j3n8w5"
Your Company
     │
 ┌───┴────┐
 ↓        ↓
Customers Partners
```

These external users might need access to a **Salesforce Experience Cloud site/portal** or another customer-facing Salesforce experience.

---

# 6. 🌐 How Customers Benefit

Imagine you're a software company.

Your customer wants to:

* View their account
* Submit support cases
* Check case status
* Access documentation
* Update their information

Instead of calling your support team every time, they can log into your customer portal.

Conceptually:

```text id="q4m8t2"
Customer
   ↓
Customer Portal
   ↓
Salesforce
   ↓
Customer's information
```

Identity features make the login and registration experience easier to manage.

---

# 7. 🤝 How Partners Benefit

Now imagine your company works with resellers.

You have:

```text id="x5k2p8"
Your Company
      │
      ├── Partner A
      ├── Partner B
      └── Partner C
```

Partners might need access to:

* Leads
* Opportunities
* Deals
* Product information
* Training
* Support

They can use a Salesforce-powered partner experience.

Identity helps them securely access the information they're supposed to have.

---

# 8. 🔑 SSO Can Benefit Customers and Partners Too

Here's an important point from the learning objectives:

> Some Identity features benefit **both employees and external users**.

SSO isn't exclusively an employee feature.

For example, a partner organization might already have its own identity system.

You could allow:

```text id="v7p1m6"
Partner Employee
       ↓
Partner Identity Provider
       ↓
SSO
       ↓
Your Salesforce Experience
```

The partner doesn't necessarily need another completely separate password just for your portal.

---

# 9. 🧠 User Registration

Now we get to an important concept:

> **User registration = how a new person creates or gets an account to access your Salesforce-powered experience.**

This is particularly relevant for **customers and partners**.

Imagine a customer visits:

```text id="q9f5k3"
yourcompany.com/support
```

They click:

> **Register**

Salesforce needs to know:

* Who are they?
* What information should they provide?
* What type of user are they?
* What access should they receive?
* Which Account should they be associated with?

That's where registration configuration matters.

---

# 10. 📝 What Should You Think About When Setting Up Registration?

There are several important questions.

## 1. Who can register?

You need to determine whether registration is:

* Open to anyone
* Restricted to certain customers
* Restricted to partners
* Invitation-based

For example:

```text id="0r5n3k"
Anyone
  ↓
Register
```

might be appropriate for a public community.

But for sensitive business data, you probably don't want:

```text id="e8w2q4"
Random person on internet
        ↓
"Hi, I'm your customer now."
```

That would be a security incident wearing a name tag.

---

# 11. 👤 What Information Should Users Provide?

Registration might ask for:

```text id="n6h4s9"
First Name
Last Name
Email
Password
Company
Phone
```

But don't ask for information you don't actually need.

You should think about:

> **What information is required to identify and properly manage this user?**

For example, if the person is a customer, you may need to associate them with the correct **Account**.

---

# 12. 🏢 Which Account Should the User Belong To?

This is particularly important for partner/customer registration.

Suppose:

```text id="v3q7m2"
ABC Corporation
      │
      ├── Rahul
      ├── Priya
      └── Arjun
```

If Rahul registers for your customer portal, Salesforce needs to know:

> Rahul belongs to **ABC Corporation**.

Otherwise, you could accidentally give him access to the wrong customer's information.

So registration and account association are closely related.

---

# 13. 🔐 What Access Should the New User Get?

This is another critical question.

You don't want registration to mean:

```text id="z5w8p1"
New User
   ↓
ALL SALESFORCE DATA
   ↓
🔥
```

Instead, the user should receive only the access appropriate for their type.

For example:

```text id="y7c4m9"
Customer User
     ↓
Their company's information
     ↓
Cases
     ↓
Support resources
```

A partner might have a different set of permissions.

---

# 14. 🌍 Real-World Registration Example

Imagine you're a SaaS company.

Your customers can access a support portal.

A customer visits:

```text id="x8p5k2"
support.yourcompany.com
```

They click:

> Register

They provide:

```text id="f4j7n3"
Name: Rahul Sharma
Email: rahul@abc.com
Company: ABC Technologies
```

Salesforce needs to:

```text id="c8w3q5"
Identify Rahul
      ↓
Associate Rahul with ABC Technologies
      ↓
Create appropriate external user
      ↓
Give correct permissions
      ↓
Allow portal access
```

Now Rahul can log in and perhaps:

```text id="s9q2m7"
Rahul
 ↓
ABC Technologies
 ↓
View cases
Create case
Check case status
```

He shouldn't suddenly see:

```text id="x3n6v8"
Microsoft
Amazon
Internal Opportunities
Employee Payroll
```

That's why registration configuration matters.

---

# 15. 🧩 Which Features Benefit Whom?

This is probably the most important part for Trailhead.

Think of the features in three groups.

## 👨‍💼 Employees

Features particularly useful for employees include:

* **Single Sign-On**
* Centralized identity management
* Login/security policies
* User provisioning and deprovisioning

Example:

```text id="y5q8p3"
Employee
  ↓
Company Identity Provider
  ↓
SSO
  ↓
Salesforce
```

---

# 16. 👥 Customers & Partners

Features particularly useful for external users include:

* Customer/partner registration
* External user authentication
* Experience Cloud access
* Social sign-on
* Self-service identity experiences

Example:

```text id="p3m7v9"
Customer
   ↓
Register / Sign In
   ↓
Customer Experience
   ↓
Salesforce
```

---

# 17. 🤝 Features That Can Benefit Both

Some identity features can benefit **employees AND external users**, depending on how they're configured.

For example:

### SSO

Employees:

```text id="c2v6x8"
Company → Salesforce
```

Partners:

```text id="m7p3q5"
Partner Company → Salesforce Experience
```

### Identity management

Both groups need:

* Secure authentication
* Controlled access
* Appropriate permissions
* Reliable account management

So don't memorize:

> "This feature belongs only to employees."

Think about **the use case**.

---

# 18. 🧠 A Very Useful Classification

Here's a simple way to remember it:

| Feature                     |         Employees        | Customers | Partners |
| --------------------------- | :----------------------: | :-------: | :------: |
| SSO                         |             ✅            |     ✅*    |    ✅*    |
| Social Sign-On              |         Sometimes        |     ✅     |     ✅    |
| User Registration           | Usually not the main use |     ✅     |     ✅    |
| Centralized Identity        |             ✅            |     ✅     |     ✅    |
| Experience Cloud access     |         ❌ usually        |     ✅     |     ✅    |
| Provisioning/deprovisioning |             ✅            |     ✅     |     ✅    |

`*` Depends on the organization's identity setup and use case.

The exact configuration determines who uses what.

---

# 19. 🧠 Employee vs Customer/Partner Identity

This distinction is worth memorizing.

### Employee identity

The organization controls the user's identity.

```text id="r6n4w8"
Company
   ↓
Employee
   ↓
Corporate Identity
   ↓
Salesforce
```

Typical goal:

> **Give employees secure access to business applications.**

---

### Customer/Partner identity

The organization is providing access to **external users**.

```text id="k3x7q9"
Customer / Partner
       ↓
Registration / External Login
       ↓
Salesforce Experience
```

Typical goal:

> **Give external users secure access to the services and data they need.**

---

# 20. 🌍 Full Real-World Example

Imagine a company called **CloudTech**.

It has:

### Employees

```text id="b6q3n7"
Salespeople
Support agents
Managers
```

They use:

```text id="m2v8p4"
Company Login
      ↓
SSO
      ↓
Salesforce
```

---

### Customers

Customers access a support portal:

```text id="r7c5k2"
Customer
   ↓
Register / Sign In
   ↓
Support Portal
   ↓
Salesforce
```

They can:

* Create cases
* View their cases
* Read support articles

---

### Partners

Partners use another Salesforce experience:

```text id="h8p4m6"
Partner
   ↓
Partner Login
   ↓
Partner Portal
   ↓
Salesforce
```

They can:

* Work with leads
* Manage opportunities
* Access partner resources

Now Salesforce Identity supports **all three groups**, but in different ways.

---

# 🧠 The Mental Model

Think of Salesforce Identity as a **digital front door**.

```text id="z6y3p8"
                    SALESFORCE
                        │
              ┌─────────┴─────────┐
              ↓                   ↓
          EMPLOYEES          EXTERNAL USERS
                                │
                         ┌──────┴──────┐
                         ↓             ↓
                     CUSTOMERS      PARTNERS
```

### Employees

> "Help me securely access my company's applications."

### Customers

> "Help me securely access my company's services/data."

### Partners

> "Help me securely collaborate with your company."

And Salesforce Identity helps all three groups authenticate and receive appropriate access.

---

# 🎯 Trailhead Cheat Sheet

### Employees benefit from:

* **SSO**
* Centralized identity management
* Easier onboarding/offboarding
* Consistent security
* Fewer passwords

### Customers and partners benefit from:

* Easy registration
* External authentication
* Self-service access
* Social sign-on where appropriate
* Secure access to Experience Cloud sites

### When setting up registration, think about:

```text id="k8m2p5"
WHO can register?
      ↓
WHAT information do they provide?
      ↓
WHICH Account do they belong to?
      ↓
WHAT access should they receive?
      ↓
HOW do we keep their access secure?
```

### The biggest distinction

> **Employees are usually authenticated through the organization's identity system, while customers and partners often need an external registration/login experience.**

### One-line takeaway

> **Salesforce Identity helps employees access business applications securely and conveniently, while customers and partners get secure self-service access to Salesforce-powered experiences. When setting up registration, the critical questions are who can register, how they're identified, which Account they're associated with, and what access they receive.**

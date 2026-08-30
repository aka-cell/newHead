
This module is about **Salesforce Identity**, which is basically Salesforce answering a very human problem:

> **“We have hundreds of employees using 15 different applications. Can we please stop making everyone remember 15 passwords?”**

Salesforce Identity helps manage **who users are, how they log in, and what applications they can access**.

---

# 1. 🧠 What is Salesforce Identity?

**Salesforce Identity** is a set of Salesforce features that helps organizations manage **user identity and access**.

In simple words:

> **Salesforce Identity = managing who can access Salesforce and other connected applications, and how they authenticate.**

Imagine a company uses:

```text id="q2h7ms"
Salesforce
Microsoft 365
Slack
Company HR system
Expense system
Customer portal
```

Without centralized identity management, employees might have:

```text id="8f4m2k"
Username + Password #1
Username + Password #2
Username + Password #3
Username + Password #4
...
```

Then someone inevitably forgets Password #3 and spends 20 minutes resetting it.

Salesforce Identity can make access much more centralized.

---

# 2. 🎯 How Does Salesforce Identity Help Administrators?

For an administrator, Salesforce Identity makes **user access easier to manage and more secure**.

An admin can manage things like:

* Who users are
* How they authenticate
* What applications they can access
* Login policies
* Single sign-on
* Connected applications
* User provisioning/deprovisioning

Think of the admin as the person managing the organization's **digital keys**.

```text id="8k2f6p"
                 ADMIN
                   │
                   ↓
             Identity System
                   │
        ┌──────────┼──────────┐
        ↓          ↓          ↓
    Salesforce   HR App    Other Apps
```

---

# 3. 🌍 Real-World Example

Suppose a company has 1,000 employees.

An employee named Sarah leaves the company.

Without centralized identity management, someone might need to manually disable Sarah's access in:

```text id="3j6m9x"
Salesforce
Email
Slack
HR system
Expense system
Analytics
```

That's a lot of opportunities to forget something.

With centralized identity management, the company can make user access much easier to manage across applications.

This is especially useful for:

* Employee onboarding
* Employee offboarding
* Security management
* Reducing password problems
* Controlling application access

---

# 4. 🔐 What is Authentication?

You'll hear this word constantly.

**Authentication = proving who you are.**

For example:

```text id="z8q4m1"
Username
   +
Password
   ↓
Salesforce checks
   ↓
"You are Sarah."
   ↓
Access granted
```

That's authentication.

Don't confuse it with **authorization**.

### Authentication

> **Who are you?**

### Authorization

> **What are you allowed to do?**

Example:

```text id="k4h8t2"
Authentication
     ↓
"I'm Sarah."

Authorization
     ↓
"Sarah can edit Opportunities."
```

That's a distinction worth remembering.

---

# 5. 🔑 Single Sign-On (SSO)

Now we get to one of the most important concepts in this module.

**Single Sign-On (SSO)** lets users log into multiple applications using **one identity/login system**.

Imagine your company uses:

```text id="v6j2p8"
Company Identity Provider
          │
     ┌────┼────┐
     ↓    ↓    ↓
 Salesforce Slack HR System
```

Sarah signs in through the company's identity system.

Then she can access the applications she's authorized to use without separately logging into each one.

### Simple definition

> **SSO = one login can give you access to multiple applications.**

---

# 6. 🌍 Real-World SSO Example

Suppose your company uses:

* Salesforce
* Microsoft 365
* Slack
* Internal HR system

You log into your company's identity provider in the morning.

Then you access Salesforce without entering another Salesforce password.

```text id="c2r9q4"
Sarah
 ↓
Company Login
 ↓
Identity Provider
 ↓
┌───────────────┐
│ Salesforce ✓  │
│ Slack ✓       │
│ HR ✓          │
└───────────────┘
```

This makes life easier for users and gives administrators centralized control.

---

# 7. 🎯 Benefits of SSO

### 1. Fewer passwords

Users don't need to remember a separate password for every application.

### 2. Easier onboarding

When someone joins the company, administrators can set up access through a centralized identity system.

### 3. Easier offboarding

When someone leaves, access can be disabled centrally.

### 4. Better security

Organizations can apply centralized authentication policies, such as stronger authentication requirements.

### 5. Better user experience

Users log in once rather than repeatedly.

---

# 8. 🌐 What is Social Sign-On?

Now Salesforce introduces another form of login.

**Social sign-on** lets users authenticate using an account from a social identity provider.

For example:

```text id="q8r4z6"
Login
 │
 ├── Salesforce account
 │
 └── Google account
```

Instead of creating another username/password specifically for the application, the user can use an existing identity from a supported provider.

Common examples in identity systems include providers such as:

* Google
* Facebook
* Apple
* Other supported identity providers

The exact providers available depend on the Salesforce configuration and use case.

---

# 9. 🆚 SSO vs Social Sign-On

This distinction is specifically in your learning objectives.

### Single Sign-On

Usually involves an organization's **identity provider**.

Example:

```text id="9c1k6m"
Company Identity Provider
          ↓
      Salesforce
```

It's commonly used in businesses.

---

### Social Sign-On

Uses an external **social identity provider**.

Example:

```text id="7m5p3z"
Google Account
      ↓
   Salesforce
```

It's commonly useful for consumer-facing applications or portals.

---

# 10. 🧠 Easy Way to Remember SSO vs Social Sign-On

Think:

### SSO

> **"Use my company identity to access multiple business applications."**

### Social Sign-On

> **"Use an existing external/social account to sign in."**

The key difference isn't merely "one login versus another."

It's **who provides the identity**.

```text id="j7f5c2"
SSO
Company Identity Provider
        ↓
    Salesforce


Social Sign-On
External Identity Provider
        ↓
    Salesforce
```

---

# 11. 🏠 What is My Domain?

Now we come to another major Salesforce Identity concept.

**My Domain gives your Salesforce org its own unique domain name.**

Instead of everyone simply accessing a generic Salesforce URL, your organization gets a customized Salesforce domain.

Conceptually:

```text id="x3q8n5"
yourcompany.my.salesforce.com
```

So your Salesforce org has its own identity on the Salesforce platform.

---

# 12. 🎯 Why is My Domain Useful?

My Domain provides several important benefits.

### 1. Unique Salesforce URL

Your organization gets its own Salesforce domain.

For example:

```text id="p9k2w7"
acme.my.salesforce.com
```

rather than relying solely on generic Salesforce addresses.

---

### 2. Supports SSO and Authentication

My Domain is important for configuring various identity and authentication features.

It gives Salesforce a unique domain associated with your organization.

---

### 3. Custom Login Experience

You can use your organization's domain as the entry point for Salesforce login.

Conceptually:

```text id="c6v1x8"
acme.my.salesforce.com
        ↓
     Login
        ↓
     Salesforce
```

---

### 4. Custom Branding

Depending on your configuration, My Domain can help provide a more organization-specific login experience.

Instead of:

> "You're logging into some giant generic Salesforce thing."

It becomes:

> "You're logging into Acme's Salesforce."

A tiny victory for corporate identity.

---

### 5. Useful for Lightning Components and Applications

My Domain is also important for Salesforce platform functionality involving:

* Lightning components
* Custom URLs
* Authentication
* Connected applications
* Salesforce APIs
* Certain Salesforce features that require a unique org domain

---

# 13. 🛠️ How to Set Up My Domain

The exact Salesforce setup screens can vary, but the basic process is:

### Step 1

Go to:

**Setup**

### Step 2

Search for:

**My Domain**

### Step 3

Open:

**My Domain**

### Step 4

Enter the domain you want.

For example:

```text id="j2r7f8"
acme
```

Salesforce turns this into a Salesforce domain such as:

```text id="p4h9s2"
acme.my.salesforce.com
```

### Step 5

Check availability.

The domain needs to be unique.

### Step 6

Register the domain.

Salesforce provisions the domain.

### Step 7

Complete any additional configuration/activation steps Salesforce presents.

After setup, your organization has its own Salesforce domain.

---

# 14. 🌍 Real-World My Domain Example

Suppose your company is called:

> ABC Technologies

You set up:

```text id="m8v3q6"
abc-technologies.my.salesforce.com
```

Employees now have a company-specific Salesforce domain.

This is particularly important when you're building an organization with custom authentication, SSO, or Salesforce applications.

---

# 15. 🧩 How Everything Fits Together

This module is actually teaching you one bigger idea:

> **Identity = knowing who someone is and controlling how they access applications.**

Imagine:

```text id="y7w3h9"
                 USER
                  │
                  ↓
           Authentication
                  │
          ┌───────┴────────┐
          ↓                ↓
         SSO         Social Sign-On
          │                │
          ↓                ↓
 Company Identity     External Identity
          │                │
          └───────┬────────┘
                  ↓
              Salesforce
                  │
                  ↓
              My Domain
                  │
                  ↓
        Your organization's
        Salesforce identity
```

---

# 16. 🧠 Important Distinction: Identity vs Permissions

Don't confuse **Salesforce Identity** with the security concepts you just learned.

They overlap, but they're not identical.

### Identity

Answers:

> **Who are you?**

Example:

```text
Sarah
```

### Authentication

Answers:

> **Can you prove you're Sarah?**

Example:

```text
Password / SSO / MFA
```

### Authorization

Answers:

> **What can Sarah access?**

Example:

```text
Accounts ✓
Opportunities ✓
Payroll ✗
```

So:

```text id="w4k8z2"
WHO ARE YOU?
      ↓
IDENTITY

CAN YOU PROVE IT?
      ↓
AUTHENTICATION

WHAT CAN YOU DO?
      ↓
AUTHORIZATION
```

That distinction will keep helping you as Salesforce security gets more advanced.

---

# 🎯 Trailhead Cheat Sheet

| Concept                 | Simple Meaning                             | Example                            |
| ----------------------- | ------------------------------------------ | ---------------------------------- |
| **Salesforce Identity** | Manage identities and access               | Managing employee access           |
| **Authentication**      | Prove who you are                          | Password, SSO                      |
| **Authorization**       | Determine what you're allowed to do        | Can edit Opportunities             |
| **SSO**                 | One organizational login for multiple apps | Company login → Salesforce + Slack |
| **Social Sign-On**      | Log in using an external identity provider | Google → Salesforce                |
| **My Domain**           | Unique domain for your Salesforce org      | `acme.my.salesforce.com`           |

### 🧠 The three things Trailhead really wants you to understand

**Salesforce Identity**

> Helps administrators manage user identity and access across Salesforce and connected applications.

**SSO vs Social Sign-On**

> **SSO** generally uses an organization's identity provider to authenticate users across applications, while **Social Sign-On** lets users authenticate through an external/social identity provider.

**My Domain**

> Gives your Salesforce org a unique domain and supports important authentication, customization, and platform capabilities.

### One-line takeaway

> **Salesforce Identity manages who users are and how they access systems; SSO simplifies business application access through one organizational identity, Social Sign-On uses an external identity provider, and My Domain gives your Salesforce org its own unique identity and entry point.**

# Week 1, Module 1: Introduction to Cloud Computing

> **Level:** complete beginner. No AWS account or experience needed.
> **Time:** about 15-20 minutes to read, 10 minutes for the quiz.
> **This module is about the cloud in general.** We start with AWS itself in Module 2.
> **New here?** Read [why learn this module](why-learn-this-module.md) first.

**By the end, you'll be able to:**

- Explain cloud computing in plain words
- Tell IaaS, PaaS and SaaS apart
- Choose between public, private, hybrid and multi-cloud
- Say what AWS secures and what you must secure

<details>
<summary><strong>📚 Table of Contents</strong></summary>

- **[🛒 Start with a problem](#start-with-a-problem)**
- **[💻 What is cloud computing?](#what-is-cloud-computing)**
- **[🔑 Five characteristics of the cloud](#five-characteristics-of-the-cloud)**
- **[📦 Service models: IaaS, PaaS, SaaS](#service-models-iaas-paas-saas)**
  - [Infrastructure as a Service (IaaS)](#infrastructure-as-a-service-iaas-)
  - [Platform as a Service (PaaS)](#platform-as-a-service-paas-)
  - [Software as a Service (SaaS)](#software-as-a-service-saas-)
- **[🌍 Deployment models](#deployment-models)**
- **[🔐 Who secures what?](#who-secures-what)**
- **[🚀 Benefits of cloud computing](#benefits-of-cloud-computing)**
- **[🎉 Fun cloud facts](#fun-cloud-facts-)**
- **[❓ Quick quiz](#quick-quiz)**
- **[📱 5-minute mission](#5-minute-mission)**
- **[🧠 Brainstorming section](#brainstorming-section-)**
  - [Scenario 1: Choosing the right service model](#-scenario-1-choosing-the-right-service-model)
  - [Scenario 2: Public or private cloud?](#-scenario-2-public-or-private-cloud)
  - [Scenario 3: Launch day](#-scenario-3-launch-day)
- **[🔮 Recap and what's next](#recap-and-whats-next)**

</details>

---

> "The cloud is just someone else's computer." An internet proverb that's both true and hilariously incomplete!

Welcome to the beginning of our **AWS Solutions Architect Associate** journey! Before we get into AWS itself, let's get the fundamentals right. Think of this as our basecamp before climbing Mount AWS. 🏔️

---

## Start with a problem

It's launch day for your online store. You normally get 500 visitors an hour. A celebrity shares your link, and now 50,000 people are trying to get in.

**With your own servers,** you bought enough machines for 500 visitors. New ones take weeks to arrive. The site goes down. If you had bought for 50,000, most of those machines would sit idle for the rest of the year.

**With the cloud,** you add servers in minutes, handle the rush, and remove them when it ends. You pay for the time you used them.

That is the main reason companies use the cloud. The rest of this lesson explains how it works.

---

## What is cloud computing?

**Cloud computing means renting computing resources, such as servers, storage and databases, over the internet and paying for what you use.**

Think of electricity. You don't build a power station at home. You plug in, use what you need, and pay the bill.

| | Your own servers | Cloud |
|---|---|---|
| **Getting started** | Buy hardware, wait for delivery | Create resources in minutes |
| **Cost** | Large payment upfront (CapEx) | Ongoing bills based on usage (OpEx) |
| **Capacity** | Guess what you'll need in advance | Add or remove as demand changes |
| **Hardware repairs** | Your team | The cloud provider |
| **Location** | Your building or data centre | The provider's data centres worldwide |

> ⚠️ **Common mistake:** "The cloud is always cheaper." It isn't. A large server left running 24/7 that nobody uses still costs money. The cloud saves money when you match resources to demand.

---

## Five characteristics of the cloud

These come from the [NIST definition of cloud computing](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-145.pdf), the standard reference.

| Characteristic | What it means | Example |
|---|---|---|
| **On-demand self-service** | You create resources yourself, without calling anyone | Launch a server from a web page |
| **Broad network access** | You reach it over the network from normal devices | Use it from a laptop or phone |
| **Resource pooling** | Many customers share the provider's hardware, kept separate from each other | Your server may share a physical machine with another company's |
| **Rapid elasticity** | Capacity grows and shrinks quickly | 2 servers at night, 20 during a sale |
| **Measured service** | Usage is metered | You're billed for the hours or storage you used |

---

## Service models: IaaS, PaaS, SaaS

The question behind all three: **how much do you want to manage yourself?**

![Pizza analogy for cloud service models](https://github.com/user-attachments/assets/651ac1b1-923e-4bd6-8b49-32d07f686c7e)

| Model | You manage | Provider manages | Examples | Choose it when |
|---|---|---|---|---|
| **On-premises** (not cloud) | Everything | Nothing | Your own data centre | You must own the hardware |
| **IaaS** (Infrastructure as a Service) | Operating system, runtime, app, data | Hardware, virtualisation, physical network | Amazon EC2, EBS, VPC | You need control over the operating system |
| **PaaS** (Platform as a Service) | App and data | All of the above, plus operating system and runtime | AWS Elastic Beanstalk | You want to focus on your code |
| **SaaS** (Software as a Service) | Your data, users and settings | Everything else | Gmail, Microsoft 365, Slack | You just want to use the software |

Let's look at each one more closely.

### Infrastructure as a Service (IaaS) 📦

- **What it is:** virtual servers, storage and networks that you rent over the internet.
- **You manage:** operating system, runtime, applications and data.
- **Provider manages:** physical servers, storage hardware, networking and virtualisation.
- **When to use it:** you want maximum control, you're moving an existing app with few changes, or you need a specialised environment.
- **AWS examples:** EC2 (virtual servers), EBS (disks for those servers), VPC (your private network).

### Platform as a Service (PaaS) 🧱

- **What it is:** a ready platform where you deploy your code.
- **You manage:** applications and data.
- **Provider manages:** operating system, runtime and the infrastructure underneath.
- **When to use it:** you want to focus on your code and use built-in deployment tools.
- **AWS examples:** Elastic Beanstalk, Amplify. RDS (managed databases) is often grouped here too.

### Software as a Service (SaaS) 🧑‍💻

- **What it is:** finished software you use through a browser or an app.
- **You manage:** your data, users and settings.
- **Provider manages:** everything else.
- **When to use it:** you want a ready-to-use app with almost no maintenance.
- **Everyday examples:** Gmail, Microsoft 365, Slack, Zoom.

**Easy way to remember it:** as you go down from IaaS to SaaS, you give up control and get less work in return.

---

## Deployment models

Service models are about **what you manage**. Deployment models are about **where it runs and who shares it**. People often mix these up.

| Model | Analogy | Good for | Trade-off |
|---|---|---|---|
| 🏙️ **Public cloud** | Renting a flat. You share the building, but your flat is yours. | Startups, web apps, changing demand | Less control over the underlying hardware |
| 🏡 **Private cloud** | Owning a house. Full control, and all the maintenance. | Strict rules that need dedicated infrastructure | Higher cost, slower to grow |
| 🏢 **Hybrid cloud** | Working from home and the office, with a connection between them. | Keeping some systems on-premises while using public cloud for others | More complex to connect and manage |
| ✈️ **Multi-cloud** | Flying with different airlines depending on the route. | Using services from two or more providers, less dependence on one | Your team must learn and run several platforms |

**Pros and cons at a glance**

| | Public | Private | Hybrid | Multi-cloud |
|---|---|---|---|---|
| **Who runs it** | A provider such as AWS, Azure or Google Cloud | One organisation, or a host working only for it | A mix of both | Two or more providers |
| **Pros** | Quick to start, easy to scale, no hardware to buy | High control, dedicated infrastructure | Flexible, lets you move step by step | Less dependence on one provider |
| **Cons** | Less control over the hardware | Higher cost, limited by what you own | Two environments to connect and secure | Needs wider skills, harder to integrate |
| **Typical user** | A startup launching an app | An organisation with strict isolation rules | A company with older systems it can't move yet | A large company using the best service from each |

> 💡 **Hybrid vs multi-cloud:** hybrid joins private or on-premises systems with public cloud. Multi-cloud uses more than one cloud provider. A company can do both.

---

## Who secures what?

AWS calls this the **shared responsibility model**, and it comes up throughout the certification.

- **AWS secures the cloud itself:** buildings, hardware, networking and the software that runs its services.
- **You secure what you put in it:** your data, who has access, and your settings.

Go back to the flat. The building owner looks after the main gate and the lifts. If you leave your own front door open, that's on you.

> ⚠️ **Real-world example:** a company makes its file storage public by mistake and customer data leaks. AWS hardware worked perfectly. The setting was the customer's responsibility.

**How security changes when you move to the cloud**

| Security area | Traditional IT | Cloud |
|---|---|---|
| **Physical security** | You guard the building and servers | The provider does |
| **Data control** | Fully in your hands | You decide on access and encryption, using the provider's tools |
| **Access control** | In-house systems | IAM (Identity and Access Management) |
| **Compliance** | You prove everything yourself | The provider certifies its part, you're still responsible for yours |
| **Disaster recovery** | You build and maintain a second site | Backup and recovery services are available, but you must set them up |
| **Threat detection** | You buy and run your own tools | Built-in services you can switch on |

---

## Benefits of cloud computing

| Benefit | What you get |
|---|---|
| **Economic** | Pay as you go, no big upfront purchase, costs that follow demand |
| **Technical** | Global reach, quick setup, access to advanced tools |
| **Operational** | Automation, and building blocks for high availability and security |

---

## Fun cloud facts 🎮

- The "E" in EC2 stands for **Elastic**, the same idea as rapid elasticity above.
- Amazon S3 launched in **2006**, before the first iPhone.
- Netflix took about **seven years** to finish moving its streaming service to AWS. Even the big names migrate step by step.
- Engineers drew the internet as a cloud in network diagrams long before cloud computing became a product.

---

## Quick quiz

Pick your answer before opening the explanation.

**1. A shopping site gets ten times its normal traffic for one weekend each year. Which cloud characteristic helps most?**

- A) Broad network access
- B) Rapid elasticity
- C) Resource pooling
- D) On-demand self-service

<details>
<summary>Show answer</summary>

**B) Rapid elasticity.** Capacity grows for the weekend and shrinks afterwards.

- **A** is about reaching the service over a network.
- **C** is about customers sharing the provider's hardware.
- **D** lets you create resources yourself, but the key need here is growing and shrinking with demand.
</details>

**2. Your team wants to upload code and have it run. Nobody wants to patch operating systems. Which model fits best?**

- A) IaaS
- B) On-premises
- C) SaaS
- D) PaaS

<details>
<summary>Show answer</summary>

**D) PaaS.** The provider looks after the operating system and runtime. You bring the code.

- **A** leaves operating system patching with you.
- **B** leaves everything with you, including hardware.
- **C** gives you finished software, not a place to run your own code.
</details>

**3. An old application needs a specific operating system version and custom system settings. You don't want to buy hardware. What do you choose?**

- A) IaaS
- B) PaaS
- C) SaaS
- D) On-premises

<details>
<summary>Show answer</summary>

**A) IaaS.** You control the operating system, and the provider owns the hardware.

- **B** normally hides the operating system, so custom system settings are limited.
- **C** gives you someone else's application.
- **D** gives you control, but you'd have to buy the hardware.
</details>

**4. A company starts using Microsoft 365 for email. What is the company still responsible for?**

- A) Updating the mail servers
- B) Replacing failed disks
- C) Managing who has an account and what they can access
- D) Fixing bugs in the email software

<details>
<summary>Show answer</summary>

**C) Managing who has an account and what they can access.** Even with SaaS, your users and data are yours to manage.

- **A, B and D** are all handled by the provider.
</details>

**5. A bank must keep its core records on its own servers but wants to run its public website on AWS, with the two connected. What is this?**

- A) Public cloud
- B) Hybrid cloud
- C) Private cloud
- D) SaaS

<details>
<summary>Show answer</summary>

**B) Hybrid cloud.** On-premises systems and public cloud work together.

- **A** would put everything on AWS.
- **C** would leave out AWS's public cloud.
- **D** is a service model, not a deployment model.
</details>

**6. A company runs its app on AWS and its data analytics on Google Cloud. It has no servers of its own. What is this?**

- A) Hybrid cloud
- B) Private cloud
- C) On-premises
- D) Multi-cloud

<details>
<summary>Show answer</summary>

**D) Multi-cloud.** It uses two public cloud providers.

- **A** needs a private or on-premises part, and there isn't one here.
- **B and C** don't fit because everything runs on public providers.
</details>

**7. A developer accidentally makes a storage bucket public and customer files leak. Under the shared responsibility model, whose job was it to prevent this?**

- A) The customer's
- B) AWS's
- C) The internet provider's
- D) Nobody's

<details>
<summary>Show answer</summary>

**A) The customer's.** Access settings on your data are your responsibility.

- **B** covers the hardware and the service itself, not the access you choose to allow.
- **C** only carries the traffic.
- **D** is wrong because the model always assigns responsibility.
</details>

**8. A startup has little cash and can't predict how many users it will get. What is the strongest reason to choose the public cloud?**

- A) It never has outages
- B) It is always the cheapest option
- C) It can start small and pay as it grows
- D) It removes all security work

<details>
<summary>Show answer</summary>

**C) It can start small and pay as it grows.** There's no large hardware purchase and no need to guess demand.

- **A** is false. Cloud services can fail, so you design for failure.
- **B** is false. Cost depends on how you use it.
- **D** is false. You still secure your data, access and settings.
</details>

**9. A test server is needed only from 9 am to 6 pm on weekdays, but it runs all the time. What is the simplest way to cut its cost?**

- A) Move to multi-cloud
- B) Stop it outside working hours
- C) Buy a physical server
- D) Move it to a bigger server

<details>
<summary>Show answer</summary>

**B) Stop it outside working hours.** Compute is metered, so a stopped server doesn't add compute charges. Attached storage can still cost money.

- **A** adds complexity and doesn't fix the waste.
- **C** adds an upfront cost.
- **D** increases the bill.
</details>

**10. Two companies' virtual servers run on the same physical machine in an AWS data centre, isolated from each other. Which characteristic is this?**

- A) Measured service
- B) Rapid elasticity
- C) Broad network access
- D) Resource pooling

<details>
<summary>Show answer</summary>

**D) Resource pooling.** The provider shares hardware between customers while keeping them separate.

- **A** is about metering usage.
- **B** is about growing and shrinking quickly.
- **C** is about access over the network.
</details>

**Your score:** 8-10, you're ready for Module 2. 5-7, reread the sections you missed. Below 5, read the lesson once more tomorrow. It sticks better the second time.

---

## 5-minute mission

No AWS account needed. Open your phone and pick **five apps** you used today.

1. Is each one SaaS, or something else?
2. What is the provider looking after for you?
3. What are *you* still responsible for?

Post your most interesting one in [Issues](https://github.com/devopswithyash/aws-zero-to-architect/issues).

---

## Brainstorming section 🧠

**Why brainstorming still matters, even with ChatGPT**

AI can give you an answer in seconds. An architect's job is knowing whether that answer fits the situation. So before you search or ask AI, take five minutes and decide for yourself.

- **Think deeper:** look at real options, not just the first result.
- **Build intuition:** learn to sense the right choice, and to explain it.
- **Bring context:** AI doesn't know your team, budget or deadline. You do.

> 🔒 **There are no answers here on purpose.** Write yours down first. We'll discuss all three scenarios next week.

### 💡 Scenario 1: Choosing the right service model

You've been asked to build a web application that stores user data, does some processing, and scales quickly at peak times. The team is small and doesn't want to manage much infrastructure.

1. Would you choose IaaS, PaaS or SaaS? Why?
2. How does each one change the control you have over the app and infrastructure?
3. What are the trade-offs between IaaS and PaaS here in flexibility, ease of use and cost?

### 🏦 Scenario 2: Public or private cloud?

A financial institution is planning its move to the cloud. It wants strong control over its data and must follow strict security and privacy rules.

1. What are the main differences between public and private cloud for this institution?
2. Why might it prefer a private cloud? Is that reason always valid?
3. Could hybrid be better? How would it work?

### 🚀 Scenario 3: Launch day

It's launch day. Your e-commerce site is about to get slammed with traffic, but it's only a temporary spike.

1. What's the best cloud setup for this?
2. How can elasticity help you scale up, and back down?
3. How do you keep costs low once the hype dies down?

### Share your thinking

Post your answer in [Issues](https://github.com/devopswithyash/aws-zero-to-architect/issues) using this format:

> **Scenario:** 1, 2 or 3
> **My choice:**
> **Why:**
> **What I'm giving up:**

Then reply to one other person: what would make their choice fail? I'll feature the best answers next week, with credit.

---

## Recap and what's next

- The cloud is rented computing you pay for as you use it.
- **Service models** (IaaS, PaaS, SaaS) decide how much you manage.
- **Deployment models** (public, private, hybrid, multi-cloud) decide where it runs.
- AWS secures the cloud. You secure what you put in it.

**Next, Module 2:** Introduction to AWS, out on Sunday 27 December. How did an online shop end up building the world's largest cloud, and what does the exam expect from you?

**Read more**

- [What is cloud computing? (AWS)](https://aws.amazon.com/what-is-cloud-computing/)
- [Shared responsibility model (AWS)](https://aws.amazon.com/compliance/shared-responsibility-model/)
- [NIST definition of cloud computing (PDF)](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-145.pdf)

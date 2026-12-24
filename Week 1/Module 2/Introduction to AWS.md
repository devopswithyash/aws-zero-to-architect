# Week 1, Module 2: Introduction to AWS

> **Level:** beginner. No AWS account needed.
> **Time:** about 20 minutes to read, 10 minutes for the quiz.
> **New here?** Read [why learn this module](why-learn-this-module.md) first.

**By the end, you'll be able to:**

- Tell the story of AWS from 2004 to today
- Name the main families of AWS services
- Explain how people use AWS and pay for it
- Name the six pillars of good AWS design
- Describe the Solutions Architect Associate exam and how to read its questions

<details>
<summary><strong>📚 Table of Contents</strong></summary>

- **[🍳 How AWS began](#how-aws-began)**
- **[📜 AWS history: 2004 to today](#aws-history-2004-to-today)**
- **[🧩 The main service families](#the-main-service-families)**
- **[🛠️ How people use AWS](#how-people-use-aws)**
- **[💰 How you pay](#how-you-pay)**
- **[🔥 When AWS itself has a bad day](#when-aws-itself-has-a-bad-day)**
- **[🏛️ What good design looks like](#what-good-design-looks-like)**
- **[🎓 Meet the exam](#meet-the-exam)**
  - [How to read an exam-style question](#how-to-read-an-exam-style-question)
- **[🔄 Same idea, different names](#same-idea-different-names)**
- **[🎉 Fun facts](#fun-facts-)**
- **[❓ Quick quiz](#quick-quiz)**
- **[📱 5-minute mission](#5-minute-mission)**
- **[🧠 Brainstorming section](#brainstorming-section-)**
  - [Scenario 1: Where would you start?](#-scenario-1-where-would-you-start)
  - [Scenario 2: Choosing a Region](#-scenario-2-choosing-a-region)
  - [Scenario 3: AWS is down](#-scenario-3-aws-is-down)
- **[🔮 Recap and what's next](#recap-and-whats-next)**

</details>

---

## How AWS began

In its early days, Amazon was an online shop with a problem. Setting up servers and storage was slow and expensive, and it kept good engineers away from building new things.

If Amazon had this problem, so did everyone else. So it began offering those building blocks to other companies, over the internet, paid for by use.

Think of a restaurant that builds a brilliant kitchen, then rents it to other cooks by the hour. The cooks no longer need to buy an oven before selling their first meal. 🍳

---

## AWS history: 2004 to today

| Year | What happened | Why it mattered |
|---|---|---|
| **2004** | SQS, a message queue, appears in preview | Parts of an app can pass work to each other without waiting |
| **2006** | S3 (storage) launches in March, then EC2 (virtual servers) in preview in August | Anyone can rent storage and servers. This is usually called the start of AWS |
| **2009** | RDS (managed databases) and VPC (private networks) arrive | Bigger companies get easier databases and their own isolated network |
| **2012** | DynamoDB launches | A managed NoSQL database built for very large scale |
| **2014** | Lambda is announced | Run code without managing servers |
| **2016** | The Mumbai Region opens in June | Apps and data can stay in India, closer to Indian users |
| **2022** | The Hyderabad Region opens in November | India gets a second AWS Region |
| **2023** | Amazon Bedrock becomes generally available | Use AI models as a service |

**See the pattern?** Each step takes over another job you used to do yourself: first storage and servers, then databases and networks, then servers altogether, and now AI models.

**AWS today:** as of December 2026, AWS lists **40 Regions** and **127 Availability Zones**. A Region is a geographic area. An Availability Zone is one or more separate data centres inside it. That's all you need for now, since Module 3 covers them properly.

---

## The main service families

Don't try to memorise every service. Learn the families first.

| Family | The question it answers | Start with |
|---|---|---|
| **Compute** | Where does my code run? | EC2, Lambda |
| **Storage** | Where do my files live? | S3, EBS, EFS |
| **Database** | Where does my organised data live? | RDS, DynamoDB |
| **Networking** | How do things connect, and how do users reach them? | VPC, Route 53, CloudFront |
| **Security and identity** | Who can do what? | IAM, KMS |
| **Messaging** | How do parts of my app talk to each other? | SQS, SNS |
| **Monitoring** | Is it healthy, and who changed what? | CloudWatch, CloudTrail |

**Put together, a simple online store might use:**

- **Route 53** to send visitors to the site
- **EC2** to run the website
- **S3** to keep product photos
- **RDS** to store orders
- **IAM** to control who on the team can touch what
- **CloudWatch** to warn you when something looks wrong

Remember the launch-day store from Module 1? We'll keep coming back to it throughout the course.

---

## How people use AWS

| Way | What it is | Good for |
|---|---|---|
| **Management Console** | A website you click through | Learning and looking around |
| **CLI** | Commands typed in a terminal | Quick, repeatable tasks |
| **SDKs** | Libraries for languages such as Python and Java | Using AWS from inside an app |
| **Infrastructure as code** | Files that describe what to build, using CloudFormation or Terraform | Teams that need the same setup every time |

Beginners usually start with the console. Real teams rely heavily on infrastructure as code, because clicking the same 40 buttons twice rarely gives the same result.

---

## How you pay

You mostly pay for three things: **compute you run, data you store, and data you transfer out**. Some services charge per request instead.

New customers can get **up to $200 in Free Tier credits**, and the Free plan runs for up to 6 months or until the credits are used. More than 30 services also have an always-free monthly allowance. Older tutorials mention "12 months free", which was the previous offer for new accounts. Check the [current Free Tier page](https://aws.amazon.com/free/) before you sign up.

> ⚠️ **If you open an account:** turn on MFA for the root user, create a billing alert, and delete what you finish using. Never share your access keys or upload them to GitHub.

---

## When AWS itself has a bad day

In October 2025, a fault in DynamoDB's automated DNS system in one Region, us-east-1 in Northern Virginia, left a key address record empty. Systems couldn't find DynamoDB, and the trouble spread to other services. Well-known apps such as Slack and Snapchat were affected, and full recovery took more than 14 hours.

**The lesson isn't "don't use the cloud".** Every system fails at some point. An architect's job is to ask, "What happens to us when this part fails?" That question sits behind a large part of the exam.

---

## What good design looks like

AWS has a checklist for judging a design, called the **Well-Architected Framework**. It has six pillars:

| Pillar | The question it asks |
|---|---|
| **Operational excellence** | Can we run it, watch it and keep improving it? |
| **Security** | Who can get in, and is the data protected? |
| **Reliability** | Does it recover when something breaks? |
| **Performance efficiency** | Are we using the right type and size of resource? |
| **Cost optimization** | Are we paying for things we don't need? |
| **Sustainability** | Are we wasting energy on idle resources? |

Look at the exam areas in the next section and you'll recognise four of these. Learn to ask these questions now, and the exam will feel familiar later.

---

## Meet the exam

From Week 2, most of what we do points towards the **AWS Certified Solutions Architect – Associate** exam, code **SAA-C03**.

| | |
|---|---|
| **Questions** | 65, of which 50 count towards your score |
| **Time** | 130 minutes |
| **Pass mark** | 720 on a scale of 100 to 1,000 |
| **Style** | Multiple choice (one right answer) and multiple response (two or more) |
| **Wrong answers** | No penalty for guessing, so never leave a question blank |
| **Scoring** | You need to pass overall, not in each area |
| **Price in India** | ₹12,829.50 plus taxes, if you buy an exam voucher from Pearson's voucher store (Mindhub) |
| **Price elsewhere** | 150 USD plus taxes. Some countries have a local price |
| **Where** | A Pearson VUE test centre, or online from home |
| **Valid for** | 3 years |
| **Must have first** | Nothing. No other certificate is required |

Prices are as of December 2026. Check the [AWS pricing page](https://aws.amazon.com/certification/policies/before-testing/) before you book.

The other 15 questions are unscored trials, and you can't tell which ones they are. Treat every question as if it counts.

**Is it too hard for a beginner?** AWS writes this exam for people with about a year of hands-on AWS experience, and suggests Cloud Practitioner first if you're completely new to IT. You can still aim straight for it. Just give yourself time, and don't rush to book.

| Exam area | Weight | In plain words | Mostly covered in |
|---|---|---|---|
| Design secure architectures | 30% | Who gets in, and is the data protected? | Weeks 2 and 7 |
| Design resilient architectures | 26% | What happens when something fails? | Weeks 2, 4, 6 and 7 |
| Design high-performing architectures | 24% | Is it fast enough, even when busy? | Weeks 3 to 6 |
| Design cost-optimized architectures | 20% | Are we paying for more than we need? | Week 8, and along the way |

### How to read an exam-style question

Several answers may work. One fits the requirement **best**, and a few words usually decide it.

| When you see... | Look for... |
|---|---|
| "Most cost-effective" | The cheapest option that still meets every requirement |
| "Least operational overhead" | A managed service, with less for you to run |
| "Highly available" | More than one Availability Zone |
| "Decouple" | A queue or events between the parts |

**Try the idea:** a team needs a relational database and wants the *least operational overhead*. Installing a database on EC2 would work, but the team would have to patch it and back it up. **RDS** fits better because AWS does much of that work.

---

## Same idea, different names

The big clouds solve the same problems with different names. Learn the idea once and you can find your way around any of them.

| What it does | AWS | Azure | Google Cloud |
|---|---|---|---|
| Virtual servers | EC2 | Virtual Machines | Compute Engine |
| File and object storage | S3 | Blob Storage | Cloud Storage |
| Run code without managing servers | Lambda | Azure Functions | Cloud Run functions |
| Your private network | VPC | Virtual Network (VNet) | VPC |
| Metrics, logs and alerts | CloudWatch | Azure Monitor | Google Cloud Observability |

They aren't identical, but knowing one makes the next much easier to learn.

---

## Fun facts 🎮

- 🍿 **Netflix pays its rival.** Netflix runs on AWS, and AWS belongs to Amazon, which also owns Prime Video. So part of the money behind your Netflix binge goes to its competitor.
- ⌨️ **One wrong input broke a big part of the internet.** In February 2017, an engineer entered one part of a command incorrectly and removed far more S3 servers than planned. [AWS explained it publicly](https://aws.amazon.com/message/41926/).
- 🙈 **The outage page had an outage.** During that same incident, AWS couldn't update its own status dashboard at first, because the tool behind it depended on S3.
- 🛏️ **The cloud went down, and so did sleep.** In the October 2025 outage, some owners of internet-connected smart beds were [left overheating or stuck upright](https://www.pcworld.com/article/2948826/these-smart-beds-began-roasting-their-owners-during-aws-outage.html). The company soon added a backup mode that works without the internet.
- 🚚 **AWS once moved data by truck.** Snowmobile was a 45-foot container that carried up to 100 petabytes, because for that much data the road could beat the internet. It was [retired in 2024](https://www.theregister.com/2024/04/17/amazon_snowmobile_delay/).
- 🌍 **EC2 was built far from Seattle.** The engineer leading it wanted to move home to South Africa, so much of it was [built in Cape Town](https://qz.com/africa/1969651/the-south-african-origins-of-andy-jassys-amazon-web-services).
- 🔢 **Route 53 isn't a random number.** It's AWS's DNS service, and DNS uses port 53.

---

## Quick quiz

Pick your answer before opening the explanation.

**1. What problem at Amazon helped lead to AWS?**

- A) It had too many unused office computers
- B) Customers wanted to rent its warehouses
- C) Setting up infrastructure was slow, costly and distracting
- D) It wanted to sell physical servers

<details>
<summary>Show answer</summary>

**C) Setting up infrastructure was slow, costly and distracting.** Amazon saw that other companies had the same problem.

- **A** isn't the story AWS tells about its origins.
- **B** is about warehouses, not computing.
- **D** is the opposite idea. AWS rents out computing so you don't buy servers.
</details>

**2. Which pair of 2006 launches is usually seen as the start of AWS as we know it?**

- A) Lambda and Bedrock
- B) RDS and VPC
- C) DynamoDB and CloudFront
- D) S3 and EC2

<details>
<summary>Show answer</summary>

**D) S3 and EC2.** Storage first, then virtual servers a few months later.

- **A** came in 2014 and 2023.
- **B** came in 2009.
- **C** came later than 2006.
</details>

**3. A store needs somewhere to keep millions of product photos. Which service is the natural starting point?**

- A) S3
- B) IAM
- C) Route 53
- D) SQS

<details>
<summary>Show answer</summary>

**A) S3.** It stores files, called objects, at very large scale.

- **B** controls access.
- **C** handles domain names.
- **D** passes messages between parts of an app.
</details>

**4. A manager asks, "Who deleted that server yesterday?" Which service would you check first?**

- A) CloudTrail
- B) CloudFront
- C) CloudWatch
- D) CloudFormation

<details>
<summary>Show answer</summary>

**A) CloudTrail.** It records actions taken in your AWS account, including who made them.

- **B** delivers content to users quickly.
- **C** shows metrics, logs and alarms. Think "how is it performing?"
- **D** creates infrastructure from files.
</details>

**5. A team needs identical test and production environments every time. What is the best approach?**

- A) Take screenshots of the console and repeat the clicks
- B) Use infrastructure as code
- C) Ask the most senior engineer to build both by hand
- D) Use the console's search bar

<details>
<summary>Show answer</summary>

**B) Use infrastructure as code.** The same files build the same setup each time, and changes can be reviewed.

- **A and C** depend on people repeating steps perfectly.
- **D** only helps you find a service.
</details>

**6. A question asks for the solution with the "least operational overhead". What is it hinting at?**

- A) Always choose EC2
- B) Always choose the cheapest option
- C) Use as many services as possible
- D) Prefer a managed service that meets the requirement

<details>
<summary>Show answer</summary>

**D) Prefer a managed service that meets the requirement.** Less work for your team is the goal.

- **A** often means more work, since you look after the operating system.
- **B** answers a "most cost-effective" question.
- **C** adds complexity.
</details>

**7. A three-person startup needs a relational database and nobody wants to handle patching or backups. What fits best?**

- A) RDS
- B) A database installed on EC2
- C) S3
- D) CloudWatch

<details>
<summary>Show answer</summary>

**A) RDS.** It's a managed relational database, so AWS handles much of the routine work.

- **B** works, but patching and backups stay with the team.
- **C** stores files. It isn't a relational database.
- **D** is for monitoring.
</details>

**8. What is the best lesson from the October 2025 us-east-1 outage?**

- A) Companies should stop using the cloud
- B) Plan for failure, including the failure of a whole Region if your business needs it
- C) AWS never fails twice
- D) Only small apps are affected by outages

<details>
<summary>Show answer</summary>

**B) Plan for failure, including the failure of a whole Region if your business needs it.** How far you go depends on how much downtime would cost you.

- **A** ignores that your own data centre can fail too.
- **C** is false. No provider can promise that.
- **D** is false. Large, well-known apps were affected.
</details>

**9. You've just opened an AWS account to practise. What should you do first?**

- A) Launch the largest server to test the speed
- B) Turn on MFA for the root user and set a billing alert
- C) Share your access keys with your study group
- D) Upload your access keys to GitHub for safekeeping

<details>
<summary>Show answer</summary>

**B) Turn on MFA for the root user and set a billing alert.** Protect the account and your money before you build anything.

- **A** can use up your credits quickly.
- **C and D** can let strangers use your account, and you could get the bill.
</details>

**10. Which SAA-C03 exam area carries the most weight?**

- A) Cost-optimized architectures
- B) High-performing architectures
- C) Resilient architectures
- D) Secure architectures

<details>
<summary>Show answer</summary>

**D) Secure architectures, at 30%.**

- **A** is 20%, **B** is 24% and **C** is 26%. They all matter, but security comes first.
</details>

**Your score:** 8-10, you're ready for Week 2. 5-7, reread the service families and the exam section. Below 5, take a break and try again tomorrow.

---

## 5-minute mission

Pick an app you use every day, such as a food delivery or shopping app.

1. List three things it must do, for example show a menu, take a payment, track a rider.
2. Match each one to an AWS service family from this lesson.
3. Which part would hurt the business most if it failed?

Post yours in [Issues](https://github.com/devopswithyash/aws-zero-to-architect/issues).

---

## Brainstorming section 🧠

> 🔒 **There are no answers here on purpose.** Write yours down first. We'll discuss them next week.

### 💡 Scenario 1: Where would you start?

Imagine this: a local bakery wants a website with a menu, photos and online orders. The budget is small, and the owner's cousin is the only "IT person".

1. Which AWS service families do they need on day one?
2. Which ones can wait?
3. Would you even recommend AWS here, or something simpler? Why?

### 🌍 Scenario 2: Choosing a Region

Imagine this: a company in Pune has customers in India and a few in the UK. It must pick one Region to start.

1. What would you ask before choosing?
2. When would a cheaper but more distant Region be a bad deal?
3. What would make you add a second Region later?

### 🔥 Scenario 3: AWS is down

Imagine this: your app runs in one Region, and that Region has a major outage at 9 pm on a Friday.

1. What do you tell customers in the first 15 minutes?
2. What could you have prepared earlier?
3. Is a full copy in a second Region worth paying for? How would you decide?

### Share your thinking

Post your answer in [Issues](https://github.com/devopswithyash/aws-zero-to-architect/issues):

> **Scenario:** 1, 2 or 3
> **My choice:**
> **Why:**
> **What I'm giving up:**

Then reply to one other person: what would make their choice fail? I'll feature the best answers next week, with credit.

---

## Recap and what's next

- AWS grew from a problem Amazon had itself: infrastructure was slow and costly to set up.
- Learn the service **families** first, then the individual services.
- You can use AWS through the console, CLI, SDKs or infrastructure as code.
- Good design has six pillars, and four of them match the exam areas.
- The exam tests **choosing the best design**, not remembering names.

**Next, Week 2:** we discuss your brainstorming answers, then go deeper into Regions and Availability Zones, followed by IAM. From here on, every module links back to the exam.

**Read more**

- [Our Origins (AWS)](https://aws.amazon.com/about-aws/our-origins/)
- [AWS Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/)
- [AWS summary of the October 2025 disruption](https://aws.amazon.com/message/101925/)
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- [Exam booking and languages](https://aws.amazon.com/certification/certified-solutions-architect-associate/)
- [Current exam prices, including INR](https://aws.amazon.com/certification/policies/before-testing/)
- [Official SAA-C03 exam guide](https://docs.aws.amazon.com/aws-certification/latest/examguides/solutions-architect-associate-03.html)

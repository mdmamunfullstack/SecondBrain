
---

# অধ্যায় ১৭.৮ – প্রতিষ্ঠানে সিদ্ধান্ত গ্রহণের প্রক্রিয়া

> [!abstract] এই অধ্যায়ের উদ্দেশ্য  
> নিজের প্রতিষ্ঠানে কীভাবে সিদ্ধান্ত নেওয়া হয়, কীভাবে অগ্রাধিকার নির্ধারণ করা হয়, নতুন সুযোগ গ্রহণের সময় পুরোনো কাজের প্রভাব বিবেচনা করা হয় এবং সিদ্ধান্ত গ্রহণে কীভাবে তথ্য ব্যবহার করা হয়, তা বোঝা।

একজন Senior Software Engineer এবং Team Lead হিসেবে শুধু ভালো কোড লেখা বা সমস্যার সমাধান করাই যথেষ্ট নয়।

আমাদের বুঝতে হবে:

- কে সিদ্ধান্ত নেয়?
- কোন কাজটি আগে করা প্রয়োজন?
- নতুন কাজ গ্রহণ করলে কোন কাজটি পিছিয়ে যাবে?
- সিদ্ধান্ত নেওয়ার জন্য কী ধরনের তথ্য প্রয়োজন?
- সিদ্ধান্তের ফলাফলের দায়িত্ব কে নেবে?

এই বিষয়গুলো বোঝা একজন কার্যকর Technical Leader হওয়ার জন্য গুরুত্বপূর্ণ।

---

# ১. সিদ্ধান্ত গ্রহণের কাঠামো – RAPID Framework

**মূল প্রশ্ন:** আমাদের প্রতিষ্ঠান কি RAPID-এর মতো কোনো Decision-Making Framework ব্যবহার করে?

RAPID হলো সিদ্ধান্ত গ্রহণের একটি কাঠামো, যেখানে সিদ্ধান্তের সঙ্গে সংশ্লিষ্ট ব্যক্তিদের দায়িত্ব স্পষ্টভাবে নির্ধারণ করা হয়।

### RAPID-এর পাঁচটি দায়িত্ব

|ভূমিকা|পূর্ণরূপ|দায়িত্ব|
|---|---|---|
|R|Recommend|সিদ্ধান্তের প্রস্তাব তৈরি করা|
|A|Agree|প্রয়োজনীয় সম্মতি বা অনুমোদন দেওয়া|
|P|Perform|সিদ্ধান্ত বাস্তবায়ন করা|
|I|Input|প্রয়োজনীয় তথ্য ও মতামত প্রদান করা|
|D|Decide|চূড়ান্ত সিদ্ধান্ত নেওয়া|

### বাস্তব উদাহরণ: Class Booking System

ধরুন, Production-এ একটি গুরুত্বপূর্ণ Booking Bug পাওয়া গেছে।

এখন কীভাবে সিদ্ধান্ত নেওয়া হবে?

|দায়িত্ব|উদাহরণ|
|---|---|
|Recommend|Team Lead Bug Fix-এর প্রস্তাব দেবেন|
|Agree|সংশ্লিষ্ট Product / Business Stakeholder|
|Input|QA, Developer এবং Support Team|
|Decide|দায়িত্বপ্রাপ্ত Engineering / Product Manager|
|Perform|নির্ধারিত Developer এবং QA|

> [!important] নেতৃত্বের শিক্ষা  
> সবাই চূড়ান্ত সিদ্ধান্ত নেবে না। তবে সঠিক সিদ্ধান্ত নেওয়ার জন্য সংশ্লিষ্ট সবার মতামত ও তথ্য নেওয়া প্রয়োজন।

### নিজের প্রতিষ্ঠানের জন্য চিন্তা করুন

- Technical Decision কে নেয়?
- Feature Priority কে নির্ধারণ করে?
- Production Bug এলে কে সিদ্ধান্ত দেয়?
- Final Decision-এর দায়িত্ব কার?
- সিদ্ধান্ত গ্রহণের দায়িত্ব কি সবার কাছে পরিষ্কার?

**আমার উন্নয়নমূলক পদক্ষেপ:**

- গুরুত্বপূর্ণ সিদ্ধান্তের জন্য দায়িত্ব নির্ধারণ করা।
- সিদ্ধান্তের রেকর্ড সংরক্ষণ করা।
- একই বিষয়ে একাধিক ব্যক্তির পরস্পরবিরোধী নির্দেশনা কমানো।

---

# ২. অগ্রাধিকার যোগাযোগ – Management থেকে Development Team

**মূল প্রশ্ন:** আমাদের প্রতিষ্ঠান কীভাবে কাজের অগ্রাধিকার বা Priority নির্ধারণ এবং যোগাযোগ করে?

Management-এর Business Goal যেন প্রতিটি Management Level-এর মাধ্যমে নির্দিষ্ট Actionable Task-এ রূপান্তরিত হয়।

### Priority Communication Flow

```mermaid
flowchart LR
    A[উচ্চপর্যায়ের ব্যবস্থাপনা] --> B[ব্যবসায়িক লক্ষ্য]
    B --> C[Product / Engineering Management]
    C --> D[Product Roadmap ও Technical Priority]
    D --> E[Team Lead]
    E --> F[Task Breakdown ও Assignment]
    F --> G[Development Team]
    G --> H[Development ও Testing]
    H --> I[Business Outcome]
```

### বাস্তব উদাহরণ

Management-এর লক্ষ্য:

**Class Booking System-এর স্থিতিশীলতা উন্নত করা।**

একজন Team Lead হিসেবে এই Business Goal-কে নির্দিষ্ট Development Task-এ রূপান্তর করতে হবে।

|অগ্রাধিকার|কাজ|প্রত্যাশিত ফলাফল|
|---|---|---|
|P1|Critical Booking Bug Fix|Production সমস্যা কমানো|
|P1|Booking Eligibility Validation|সঠিক Booking Decision|
|P1|Payment Calculation যাচাই|সঠিক Payment|
|P2|Attendee Import উন্নয়ন|নির্ভরযোগ্য Data Import|
|P2|Regression Test যুক্ত করা|পুরোনো Bug ফিরে আসা কমানো|
|P3|Existing Code Refactoring|Code Maintainability উন্নত করা|

### প্রতিটি Task-এর জন্য যা নিশ্চিত করতে হবে

- Business Objective
- Priority (P1/P2/P3)
- Expected Outcome
- Assigned Owner
- Estimated Effort
- Deadline
- Definition of Done
- Testing Requirements
    

> [!tip] Team Lead-এর দায়িত্ব  
> Management-এর নির্দেশনা সরাসরি Developer-এর কাছে পাঠিয়ে দেওয়া যথেষ্ট নয়। সেটিকে পরিষ্কার Technical Task এবং Expected Outcome-এ রূপান্তর করতে হবে।

### নিজের প্রতিষ্ঠান সম্পর্কে চিন্তা করুন

- Management কীভাবে Priority জানায়?
- Team Lead কীভাবে সেই Priority-কে Task-এ রূপান্তর করেন?
- Developer কি বুঝতে পারেন কেন কাজটি গুরুত্বপূর্ণ?
- Priority পরিবর্তন হলে সবাই কি তা জানতে পারেন?
    

---

# ৩. Opportunity Cost – একটি কাজের জন্য অন্য কাজের প্রভাব

**মূল প্রশ্ন:** নতুন কোনো সুযোগ বা জরুরি কাজ এলে অন্য চলমান কাজের Trade-off কীভাবে মূল্যায়ন করা হয়?

### Opportunity Cost কী?

একটি কাজ বেছে নেওয়ার কারণে যে সবচেয়ে গুরুত্বপূর্ণ বিকল্প কাজটি পিছিয়ে যায় বা বাদ পড়ে, সেটিই Opportunity Cost।

সহজ ভাষায়:

**নতুন একটি কাজ করার জন্য আমরা কোন গুরুত্বপূর্ণ কাজটি করতে পারছি না, সেটি বোঝাই Opportunity Cost।**

### বাস্তব উদাহরণ

আপনার Team বর্তমানে দুটি কাজ করছে:

|কাজ|আনুমানিক সময়|অগ্রাধিকার|
|---|---|---|
|নতুন Booking Feature|৩ দিন|P2|
|Production Booking Bug|১ দিন|P1|

এমন সময় Management একটি নতুন Urgent Client Request দিল।

এখন সিদ্ধান্ত নেওয়ার আগে বিবেচনা করতে হবে:

১. নতুন Request কি Business-এর জন্য বেশি গুরুত্বপূর্ণ?
২. Production Bug কি আগে সমাধান করা প্রয়োজন?
৩. নতুন কাজ নিলে কোন Feature পিছিয়ে যাবে?
৪. অতিরিক্ত Developer দেওয়া সম্ভব কি?
৫. Delivery Date পরিবর্তনের অনুমোদন কে দেবেন?

### Decision Evaluation Matrix

|বিষয়|যে প্রশ্নটি করতে হবে|
|---|---|
|Business Impact|কোন কাজটি ব্যবসার জন্য বেশি মূল্য তৈরি করবে?|
|Urgency|কোন কাজটি এখনই করা প্রয়োজন?|
|Risk|কাজটি না করলে কী ধরনের ঝুঁকি তৈরি হবে?|
|Effort|কত সময় ও Resource প্রয়োজন?|
|Opportunity Cost|কোন চলমান কাজটি পিছিয়ে যাবে?|
|Dependencies|অন্য Team বা Release-এর ওপর কী প্রভাব পড়বে?|

### Management-কে Trade-off জানানো

উদাহরণ:

```
আমরা যদি আজ নতুন জরুরি Booking Request গ্রহণ করি,
তাহলে পরিকল্পিত Attendee Import Feature প্রায়
দুই কর্মদিবস পিছিয়ে যাবে।

অনুগ্রহ করে নিশ্চিত করুন, আমরা কি বর্তমান
Development Priority পরিবর্তন করব?
```

> [!warning] গুরুত্বপূর্ণ শিক্ষা  
> আগে থেকেই পূর্ণ Sprint বা Workload-এর মধ্যে নতুন জরুরি কাজ যুক্ত করবেন না, কিন্তু পুরোনো কাজের প্রভাব গোপন রাখবেন না। Trade-off স্পষ্টভাবে জানিয়ে অনুমোদন নিন।

### নিজের Team-এর জন্য নিয়ম তৈরি করুন

- Urgent Production Bug মূল্যায়ন করা।
- নতুন কাজ নেওয়ার আগে Existing Priority পর্যালোচনা করা।
- Delivery Impact জানানো।
- Resource Availability যাচাই করা।
- প্রয়োজন হলে Management-এর অনুমোদন নেওয়া।
- Monday.com-এ নতুন Priority ও Deadline আপডেট করা।
    

---

# ৪. Data-Driven Decision-Making – তথ্যের ভিত্তিতে সিদ্ধান্ত গ্রহণ

**মূল প্রশ্ন:** আমাদের Team বা প্রতিষ্ঠান সিদ্ধান্ত নেওয়ার জন্য কী ধরনের Data ব্যবহার করে?

শুধু অনুমান, ব্যক্তিগত মতামত বা অভিজ্ঞতার ভিত্তিতে সিদ্ধান্ত না নিয়ে নির্ভরযোগ্য তথ্য ব্যবহার করা উচিত।

### Software Development Team-এর Data Sources

|Data Source|কী ধরনের তথ্য পাওয়া যায়|
|---|---|
|Monday.com|Task Progress, Backlog, Delay|
|GitHub|Code Changes, Pull Requests, Reviews|
|QA Reports|Bug এবং Regression Failure|
|Production Logs|Runtime Exceptions|
|SQL Server|Booking ও Payment Data Integrity|
|Support Tickets|Customer Complaints|
|Sprint Reports|Delivery Performance|
|Monitoring Tools|API Response Time ও Availability|

### বাস্তব উদাহরণ: Booking Issue বৃদ্ধি পাচ্ছে

Management জানতে চাইল:

**"আমাদের Booking-সংক্রান্ত সমস্যা কেন বাড়ছে?"**

অনুমান করে উত্তর না দিয়ে তথ্য সংগ্রহ করুন।

১. গত ৩০ দিনের Booking-সংক্রান্ত Bug।

২. কোন Module-এ সবচেয়ে বেশি Bug হচ্ছে।

৩. কতগুলো Production Issue হয়েছে।

৪. QA Regression Failure Rate।

৫. Payment ও Booking Failure Logs।

৬. আগের Release-এর সঙ্গে বর্তমান Release-এর তুলনা।

এরপর Root Cause Analysis করে সিদ্ধান্ত নিতে হবে কোন Module-এ বেশি Engineering Effort দেওয়া প্রয়োজন।

### Data Quality Checklist

- Data Source কি নির্ভরযোগ্য?
    
- Data কি আপডেটেড?
    
- প্রয়োজনীয় Data কি সম্পূর্ণ?
    
- ফলাফল কি যাচাই করা সম্ভব?
    
- Decision Maker-রা কি Data Access করতে পারেন?
    
- আমরা কি সঠিক Business Outcome পরিমাপ করছি?
    

> [!important] মূল শিক্ষা  
> Data ব্যবহার করতে হবে তিনটি প্রশ্নের উত্তর পাওয়ার জন্য:
> 
> ১. কী ঘটছে?
> 
> ২. কেন ঘটছে?
> 
> ৩. এখন আমাদের কী করা উচিত?

---

# ৫. নিজের প্রতিষ্ঠানের জন্য Action Plan

এই অংশে নিজের প্রতিষ্ঠানের বাস্তব পরিস্থিতি বিশ্লেষণ করুন।

## Exercise 1 – Decision-Making

**প্রশ্ন:**

- Technical এবং Business Decision কে নেয়?
    
- কোনো Decision-Making Framework আছে কি?
    
- সিদ্ধান্ত গ্রহণের দায়িত্ব কি Documented?
    

**আমার পর্যবেক্ষণ:**

লিখুন...

**যে বিষয়ে উন্নতি করতে চাই:**

লিখুন...

## Exercise 2 – Priority Communication

**প্রশ্ন:**

- Management কীভাবে Priority জানায়?
    
- Business Objective কীভাবে Development Task-এ রূপান্তরিত হয়?
    
- Team কি বুঝতে পারে কেন একটি কাজ গুরুত্বপূর্ণ?
    

**আমার পর্যবেক্ষণ:**

লিখুন...

**যে বিষয়ে উন্নতি করতে চাই:**

লিখুন...

## Exercise 3 – Opportunity Cost

**প্রশ্ন:**

- Urgent Request কীভাবে Handle করা হয়?
    
- কোন Existing Task পিছিয়ে যাবে, তা কে সিদ্ধান্ত নেয়?
    
- Delivery Impact কি আগে থেকেই জানানো হয়?
    

**আমার পর্যবেক্ষণ:**

লিখুন...

**যে বিষয়ে উন্নতি করতে চাই:**

লিখুন...

## Exercise 4 – Data-Driven Decisions

**প্রশ্ন:**

- আমাদের Team কী ধরনের Data ব্যবহার করে?
    
- Data কোথা থেকে আসে?
    
- Decision Maker-দের কাছে Data কীভাবে পৌঁছায়?
    
- আমরা কি বাস্তব তথ্যের ভিত্তিতে সিদ্ধান্ত নিই, নাকি অনুমানের ভিত্তিতে?
    

**আমার পর্যবেক্ষণ:**

লিখুন...

**যে বিষয়ে উন্নতি করতে চাই:**

লিখুন...

---

# ৬. Team Lead হিসেবে বাস্তবায়ন পরিকল্পনা

Team-এর মধ্যে চারটি ছোট Management Practice চালু করতে পারেন।

|Practice|কতবার|উদ্দেশ্য|
|---|---|---|
|Priority Review|প্রতি সপ্তাহে|Team-এর Priority সমন্বয়|
|Decision Log|গুরুত্বপূর্ণ সিদ্ধান্তের সময়|সিদ্ধান্তের রেকর্ড রাখা|
|Trade-off Discussion|Priority পরিবর্তনের সময়|কাজের প্রভাব জানানো|
|Data Review|সাপ্তাহিক / মাসিক|তথ্যের ভিত্তিতে সিদ্ধান্ত|

## Decision Log Template

|তারিখ|সিদ্ধান্ত|কারণ|দায়িত্বপ্রাপ্ত|প্রভাব|
|---|---|---|---|---|
|২৬ Nov|Booking Bug আগে Fix|Production Risk|Team Lead|Feature পিছিয়েছে|

## Weekly Priority Review Checklist

- বর্তমান Priority পর্যালোচনা করা।
    
- Urgent Production Issue চিহ্নিত করা।
    
- Blocked Task পর্যালোচনা করা।
    
- Team Resource Availability যাচাই করা।
    
- নতুন Request মূল্যায়ন করা।
    
- Trade-off আলোচনা করা।
    
- Monday.com আপডেট করা।
    
- Owner ও Delivery Expectation নিশ্চিত করা।
    

---

# ৭. এই অধ্যায় থেকে আমার শেখা

১. **Decision Clarity:** কে চূড়ান্ত সিদ্ধান্ত নেবে, তা পরিষ্কার থাকতে হবে।

২. **Priority Alignment:** Business Goal-কে Actionable Development Task-এ রূপান্তর করতে হবে।

৩. **Trade-off Awareness:** নতুন কাজ গ্রহণের আগে বুঝতে হবে কোন Existing কাজ পিছিয়ে যাবে।

৪. **Data-Driven Decisions:** অনুমানের পরিবর্তে নির্ভরযোগ্য তথ্য ব্যবহার করতে হবে।

৫. **Accountability:** প্রতিটি গুরুত্বপূর্ণ সিদ্ধান্তের জন্য দায়িত্বপ্রাপ্ত ব্যক্তি এবং প্রত্যাশিত ফলাফল নির্ধারণ করতে হবে।

> [!quote] আমার Leadership Reminder  
> একজন Team Lead হিসেবে আমার দায়িত্ব শুধু Team-কে Task দেওয়া নয়।
> 
> আমার দায়িত্ব হলো Team-কে বোঝানো:
> 
> - আমরা কেন কাজটি করছি?
>     
> - কেন এটি এখন গুরুত্বপূর্ণ?
>     
> - এটি সম্পন্ন হলে কী Business Value তৈরি হবে?
>     
> - এই কাজটি করতে গিয়ে আমরা অন্য কোন কাজটি পিছিয়ে দিচ্ছি?
>     

---

# ৮. আমার ব্যক্তিগত অঙ্গীকার

**এই সপ্তাহে আমি যে একটি বিষয়ে উন্নতি করব:**

লিখুন...

**Manager-এর সঙ্গে যে বিষয়টি আলোচনা করব:**

লিখুন...

**Team-এর মধ্যে যে একটি নতুন Practice চালু করব:**

লিখুন...

**কীভাবে বুঝব আমার উন্নতি হয়েছে:**

লিখুন...

---

# ৯. Related Notes

- [[Chapter 17 - Decision Making]]
    
- [[RAPID Decision-Making Framework]]
    
- [[Opportunity Cost]]
    
- [[Priority Management]]
    
- [[Technical Leadership]]
    
- [[Team Lead Weekly Review]]
    
- [[Data-Driven Decision Making]]
    
- [[Engineering Management]]
    

---

# Reference

- **বই:** Own Your Tech Career
    
- **লেখক:** Don Jones
    
- **অধ্যায়:** 17
    
- **সেকশন:** 17.8 – Action Items
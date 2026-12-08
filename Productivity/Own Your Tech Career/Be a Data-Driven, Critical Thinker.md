---

title: "Be a Data-Driven, Critical Thinker"  
chapter: 15  
book: "Own Your Tech Career"  
author: "Don Jones"  
tags:

- career-development
    
- critical-thinking
    
- data-driven
    
- leadership
    
- software-engineering
    
- decision-making  
    status: learning
    

---

# Chapter 15: Be a Data-Driven, Critical Thinker

> [!quote] মূল শিক্ষা  
> কোনো সিদ্ধান্ত শুধু ব্যক্তিগত বিশ্বাস, অভিজ্ঞতা বা অনুমানের ভিত্তিতে নেওয়া উচিত নয়। যতটা সম্ভব Data, Evidence এবং Verified Facts-এর ভিত্তিতে সিদ্ধান্ত নিতে হবে।

## 1. Data-Driven Thinking কী?

Data-Driven Thinking হলো কোনো সিদ্ধান্ত নেওয়ার আগে তথ্য সংগ্রহ, যাচাই ও বিশ্লেষণ করে সিদ্ধান্ত নেওয়ার পদ্ধতি।

আমরা অনেক সময় নিজের অভিজ্ঞতা ও ধারণাকে সত্য মনে করি। কিন্তু ব্যক্তিগত অভিজ্ঞতা সবসময় সম্পূর্ণ সত্যের প্রতিনিধিত্ব করে না।

### উদাহরণ: Production Bug

ধরো, তোমার Class Booking API ধীরগতিতে চলছে।

|চিন্তার ধরন|বক্তব্য|
|---|---|
|Gut Feeling|আমার মনে হয় Database-এর সমস্যা।|
|Opinion|আমার মতে EF Core ব্যবহার করার কারণেই API Slow।|
|Theory|আমার ধারণা, কিছু inefficient SQL query API response time বাড়াচ্ছে।|
|Data-Driven|Monitoring অনুযায়ী ৭০% slow request-এ নির্দিষ্ট SQL query execution ২ সেকেন্ডের বেশি সময় নিচ্ছে।|

**শিক্ষা:** সমস্যা সম্পর্কে ধারণা করা সহজ, কিন্তু Evidence দিয়ে কারণ প্রমাণ করাই Critical Thinking।

---

## 2. In Business, Never "Believe"

লেখক কর্মক্ষেত্রে Believe শব্দের পরিবর্তে আরও নির্দিষ্ট শব্দ ব্যবহার করতে বলেছেন।

### Believe, Theory ও Opinion-এর পার্থক্য

|বিষয়|অর্থ|উদাহরণ|
|---|---|---|
|Believe|পর্যাপ্ত প্রমাণ ছাড়াই কোনো কিছুকে সত্য মনে করা|I believe our API has a performance problem.|
|Theory|Evidence-এর ভিত্তিতে তৈরি পরীক্ষাযোগ্য ব্যাখ্যা|I have a theory that inefficient SQL queries are causing the slowdown.|
|Opinion|কোনো বিষয়ে ব্যক্তিগত মতামত|In my opinion, we should refactor the booking module.|
|Fact|যাচাইযোগ্য ও প্রমাণসমর্থিত তথ্য|The API response time was 3.2 seconds in the recorded test.|

### কর্মক্ষেত্রে কীভাবে বলব?

|এড়িয়ে চলবে|এর পরিবর্তে বলবে|
|---|---|
|I believe this is the problem.|The evidence suggests this may be the problem.|
|I think this will work.|Based on our test results, this approach looks promising.|
|Everyone likes this feature.|Our user feedback indicates a preference for this feature.|
|This is the best technology.|This option meets our requirements better based on these criteria.|
|The database is slow.|The SQL execution time is consistently above our target.|

> [!important] মনে রাখবে  
> Theory পরীক্ষাযোগ্য হতে পারে, Opinion ব্যক্তিগত মূল্যায়ন এবং Fact-এর পক্ষে নির্ভরযোগ্য Evidence থাকতে হবে।

---

## 3. Critical Thinking Framework

একটি দাবি বা সিদ্ধান্ত যাচাই করার জন্য চারটি বিষয় বিবেচনা করব।

### 3.1 Falsifiable – এটি কি পরীক্ষা করা সম্ভব?

কোনো বক্তব্য সত্য বা মিথ্যা প্রমাণ করার উপায় থাকতে হবে।

**উদাহরণ:**

"Booking API response time is above 2 seconds for 30% of requests."

এটি Application Monitoring দিয়ে যাচাই করা সম্ভব।

### 3.2 Proof – কী প্রমাণ আছে?

কোনো দাবি করার আগে Evidence সংগ্রহ করতে হবে।

উদাহরণ:

- Application Logs
    
- SQL Execution Plans
    
- API Response Time
    
- Database Metrics
    
- Automated Test Results
    

### 3.3 Reliable – Source কি নির্ভরযোগ্য?

Data কোথা থেকে এসেছে এবং Source কতটা বিশ্বাসযোগ্য তা যাচাই করতে হবে।

উদাহরণ:

- Production Monitoring
    
- Verified Database Records
    
- Reproducible Test Results
    
- Official Documentation
    

### 3.4 Complete – Data কি সম্পূর্ণ?

শুধু নিজের বক্তব্যের পক্ষে থাকা Data দেখলে চলবে না।

উদাহরণ:

Booking Failure বিশ্লেষণ করার সময় শুধু Failed Booking নয়, Successful Booking এবং Cancelled Booking-এর তথ্যও বিবেচনা করতে হবে।

> [!tip] Critical Thinking Rule  
> Evidence সংগ্রহ করো → Source যাচাই করো → Missing Information খুঁজে বের করো → Alternative Explanation বিবেচনা করো → সিদ্ধান্ত নাও।

---

## 4. Technology Decision: Preference vs Business Facts

কোনো Technology universally best নয়। কোন Technology ভালো হবে তা নির্ভর করে Business Requirements, Existing Infrastructure, Team Skills, Cost এবং Maintenance-এর ওপর।

### উদাহরণ: Windows vs Linux

একজন বললেন:

"Windows is better than Linux."

এটি একটি Comparative Opinion। এখন আমাদের জানতে হবে কেন।

|বিষয়|Business Evidence|
|---|---|
|Team Expertise|প্রতিষ্ঠানের অধিকাংশ Admin Windows জানেন।|
|Application Compatibility|Application Windows ও Linux উভয় পরিবেশে চলতে পারে।|
|Support Agreement|Windows-এর Enterprise Support Agreement আছে।|
|Existing Infrastructure|প্রতিষ্ঠানে চারটি Linux Server রয়েছে।|
|Maintenance|দুই প্ল্যাটফর্মের Maintenance Cost তুলনা করতে হবে।|

### Critical Questions

- Windows এবং Linux-এর Total Cost of Ownership কত?
    
- কোনটিতে Application Performance ভালো?
    
- Security এবং Patching কে পরিচালনা করবে?
    
- Team-এর Learning Cost কত?
    
- Long-term Maintenance কোনটিতে সহজ?
    

**সিদ্ধান্ত:** Windows ভালো নাকি Linux ভালো, সেটি নয়; আমাদের Business-এর জন্য কোনটি বেশি উপযুক্ত সেটি নির্ধারণ করতে হবে।

একই পদ্ধতি Java vs C#, Cisco vs Juniper অথবা SQL Server vs PostgreSQL সিদ্ধান্তের ক্ষেত্রেও প্রযোজ্য।

---

## 5. Theory vs Fact: Source Control System

ধরো, একজন Developer বললেন:

"We will save time if we adopt this new source control system."

এটি Fact নয়। এটি একটি Theory, যা পরীক্ষা করা প্রয়োজন।

ধরি:

- Developer সংখ্যা = ১০ জন
    
- বর্তমান Source Control Overhead = ৪ ঘণ্টা/Developer/Week
    

### বর্তমান সময়ের অপচয়

```
10 Developers × 4 Hours
= 40 Hours / Week

40 × 4 Weeks
= 160 Hours / Month

40 × 52 Weeks
= 2,080 Hours / Year
```

### Hypothesis

"Our hypothesis is that adopting the new source control system will reduce developer overhead from 4 hours to 1 hour per week."

### কীভাবে যাচাই করব?

1. বর্তমান System-এর Overhead Time পরিমাপ করব।
    
2. নতুন System-এর Migration Cost হিসাব করব।
    
3. Developer Training Time হিসাব করব।
    
4. নতুন System চালু করার পর একই Metric পরিমাপ করব।
    
5. দুই System-এর ফলাফল তুলনা করব।
    

**সিদ্ধান্ত:** নতুন System সত্যিই সময় বাঁচায় কি না, তা বাস্তব Data দিয়ে প্রমাণ করতে হবে।

---

## 6. Customer Research: Don't Blindly Trust Data

কোনো Report বা Graph দেখেই সিদ্ধান্ত নেওয়া উচিত নয়। Data কীভাবে সংগ্রহ করা হয়েছে সেটিও যাচাই করতে হবে।

### উদাহরণ: Home Screen Redesign

Product Meeting-এ একজন বললেন:

"We need to rearrange the home screen because users find it confusing."

তিনি একটি Survey Report দেখালেন।

Survey Question ছিল:

"Do you find the home screen extremely confusing and difficult to use?"

মাত্র ১০ জন User-এর কাছ থেকে Feedback নেওয়া হয়েছে।

### এখানে সমস্যাগুলো কী?

**Problem 1: Leading Question**

প্রশ্নটি এমনভাবে করা হয়েছে, যা User-কে একটি নির্দিষ্ট উত্তরের দিকে প্রভাবিত করতে পারে।

ভালো প্রশ্ন:

"How easy or difficult is it for you to navigate the home screen?"

**Problem 2: Small Sample Size**

মাত্র ১০ জন User-এর মতামত দিয়ে সব User-এর অভিজ্ঞতা সম্পর্কে সিদ্ধান্ত নেওয়া যায় না।

**Problem 3: Selection Bias**

কাদের Survey করা হয়েছে? তারা কি প্রকৃত User Base-এর প্রতিনিধিত্ব করে?

### Survey যাচাইয়ের Checklist

- Survey কতজন User-এর মধ্যে পরিচালিত হয়েছে?
    
- User নির্বাচন কীভাবে করা হয়েছে?
    
- প্রশ্নগুলো Neutral ছিল কি?
    
- User-দের অভিজ্ঞতা কি প্রকৃত User Base-এর প্রতিনিধিত্ব করে?
    
- বিপরীত মতামতও বিবেচনা করা হয়েছে?
    
- সিদ্ধান্তের পক্ষে যথেষ্ট Evidence আছে কি?
    

> [!warning] গুরুত্বপূর্ণ  
> Sample Size বড় হলেই Survey নির্ভুল হয় না। Sampling Method, Selection Bias এবং Question Quality-ও গুরুত্বপূর্ণ।

---

## 7. Data Itself Can Be Biased

লেখকের গুরুত্বপূর্ণ বক্তব্য:

> Data does not collect itself. It is collected by people, or by computers that have been programmed by people.

মানুষ Data সংগ্রহ করে অথবা Computer System তৈরি করে Data সংগ্রহ করায়। তাই মানুষের Bias Data Collection Process-এও প্রবেশ করতে পারে।

### উদাহরণ: Class Booking Failure Report

ধরো, একটি Report বলছে:

"Booking failures increased by 30%."

এখনই কি বলা যাবে Booking System খারাপ হয়েছে?

না। আগে যাচাই করতে হবে:

|যাচাইয়ের বিষয়|প্রশ্ন|
|---|---|
|Booking Volume|আগের ও বর্তমান Booking Volume কত?|
|Failure Definition|Failure-এর সংজ্ঞা পরিবর্তিত হয়েছে কি?|
|Cancelled Booking|Cancelled Booking-কে Failure ধরা হয়েছে কি?|
|Duplicate Requests|Duplicate Request একাধিকবার গণনা হয়েছে কি?|
|Validation|নতুন কোনো Validation যোগ হয়েছে কি?|
|SQL Query|Report-এর SQL Query সঠিক কি?|

### Data Quality vs Data Quantity

|Data Quality|Data Quantity|
|---|---|
|তথ্য সঠিক কি না|তথ্যের পরিমাণ|
|Source নির্ভরযোগ্য কি না|কতগুলো Record|
|Context সম্পূর্ণ কি না|Dataset কত বড়|
|Measurement Consistent কি না|কতবার Data সংগ্রহ হয়েছে|

বেশি Data মানেই ভালো Decision নয়।

---

## 8. Apply Critical Thinking to Class Booking System

আমাদের Class Booking System-এর কয়েকটি গুরুত্বপূর্ণ Business Logic বিবেচনা করি।

|Business Area|সাধারণ Assumption|Evidence to Collect|
|---|---|---|
|Booking Eligibility|Eligibility Logic ভুল|Eligibility Rules ও Rejection Logs|
|Subscription Calculation|Subscription Calculation Bug|Subscription Records ও Calculation Results|
|Dynamic Pricing|Price Calculation ভুল|Pricing Rules ও Expected vs Actual Price|
|Session Capacity|Capacity Calculation ভুল|Reserved, Confirmed ও Cancelled Attendee Count|
|Payment Failure|Gateway Problem|Gateway Response ও Transaction Logs|
|Duplicate Attendees|Import Code সমস্যা|MID, Import Logs ও Duplicate Records|
|Member Transfer|Transfer Logic ভুল|Original Member ID ও Transfer Audit|

### Practical Example: Booking API Performance

**Claim:**

"Our Booking API is slow because of EF Core."

এটি এখনো প্রমাণিত Fact নয়।

**Hypothesis:**

"Some inefficient database queries may be contributing to high API response times."

**Evidence:**

- API Latency
    
- SQL Execution Duration
    
- SQL Execution Plan
    
- Application Traces
    
- Database Wait Statistics
    

**Validation:**

1. Slow API Endpoint শনাক্ত করব।
    
2. সংশ্লিষ্ট SQL Query বিশ্লেষণ করব।
    
3. Execution Plan পরীক্ষা করব।
    
4. Query Optimization-এর আগে ও পরে Performance তুলনা করব।
    
5. প্রয়োজন হলে EF Core, Dapper অথবা Stored Procedure-এর উপযুক্ততা বিবেচনা করব।
    

**Decision:** Evidence যা সমর্থন করবে, সেই অনুযায়ী পরিবর্তন করব।

---

## 9. Technology Decision Framework for Team Leads

কোনো নতুন Technology বা Architecture গ্রহণের আগে এই সাতটি ধাপ অনুসরণ করব।

1. Define the Problem – প্রকৃত Business Problem কী?
    
2. Identify Options – কী কী বিকল্প রয়েছে?
    
3. Collect Evidence – Performance, Cost, Security ও Compatibility যাচাই।
    
4. Validate Data – Data Source, Quality ও Completeness পরীক্ষা।
    
5. Compare Alternatives – একই Criteria দিয়ে তুলনা।
    
6. Make a Decision – Evidence ও Business Requirements অনুযায়ী সিদ্ধান্ত।
    
7. Measure Results – সিদ্ধান্তের পর Expected Outcome অর্জিত হয়েছে কি না যাচাই।
    

---

## 10. Team Lead Meeting Questions

Technical Meeting-এ নিচের প্রশ্নগুলো ব্যবহার করব।

|কেউ বললে|আমার প্রশ্ন|
|---|---|
|This is the best solution.|What evidence supports this?|
|The database is slow.|Which query or metric indicates that?|
|Everyone likes this feature.|How was user feedback collected?|
|We should use CQRS.|Which problem will CQRS solve?|
|This developer is slow.|What are the actual blockers and measurements?|
|This will save time.|How will we measure the time saved?|

---

## 11. Personal Action Items

- Unsupported Believe-এর পরিবর্তে Evidence-based Statement ব্যবহার করব।
    
- Technical Decision নেওয়ার আগে Problem Define করব।
    
- Data Source যাচাই করব।
    
- নিজের Personal Bias শনাক্ত করব।
    
- Survey ও Report-এর Collection Process যাচাই করব।
    
- Alternative Explanation বিবেচনা করব।
    
- Decision নেওয়ার পর Result Measure করব।
    

## 12. Personal Reflection

নিজেকে প্রতিদিন প্রশ্ন করব:

1. আমি কি Evidence-এর ভিত্তিতে সিদ্ধান্ত নিচ্ছি?
    
2. নাকি নিজের পছন্দের Solution-কে সঠিক প্রমাণ করার চেষ্টা করছি?
    
3. Data কি সম্পূর্ণ ও নির্ভরযোগ্য?
    
4. অন্য কোনো ব্যাখ্যা থাকতে পারে কি?
    
5. আমার সিদ্ধান্ত ভুল প্রমাণিত হলে আমি কি সেটি পরিবর্তন করতে প্রস্তুত?
    

---

## 13. Final Lessons

> [!success] My Key Takeaways
> 
> 1. Don't assume. Investigate.
>     
> 2. Don't defend your opinion. Test your theory.
>     
> 3. Don't trust data blindly. Validate its source.
>     
> 4. Don't choose technology based on personal preference.
>     
> 5. Don't make decisions using incomplete evidence.
>     
> 6. Measure the outcome after every important decision.
>     

### My Leadership Principle

একজন ভালো Technical Leader সবসময় সঠিক উত্তর জানেন না। কিন্তু তিনি সঠিক প্রশ্ন করতে জানেন, Evidence খুঁজতে জানেন এবং নিজের সিদ্ধান্ত পরিবর্তন করতেও প্রস্তুত থাকেন।

**Don't choose technology because you like it. Choose it because the evidence and business requirements justify it.**

---

## Related Notes

- [[Critical Thinking Exercises]]
    
- [[Evidence-Based Decision Making]]
    
- [[Technical Decision Record (TDR)]]
    
- [[Root Cause Analysis]]
    
- [[Software Testing Strategy]]
    
- [[Engineering Leadership]]
    
- [[Data-Driven Team Management]]
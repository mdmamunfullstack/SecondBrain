# **Module 14: Testing the Application Code — বাংলা সারসংক্ষেপ**

এই মডিউলের মূল বিষয় হলো **ASP.NET Core Clean Architecture অ্যাপ্লিকেশনে কীভাবে Unit Test এবং Integration Test লিখতে হয়।**

GloboTicket application-এর Application, Persistence এবং API layer-এর কোডগুলো সঠিকভাবে কাজ করছে কি না, তা স্বয়ংক্রিয়ভাবে যাচাই করাই এই মডিউলের উদ্দেশ্য।

## **১. Software Testing-এর তিনটি প্রধান ধরন**

**১. Unit Testing**

একটি নির্দিষ্ট class বা method আলাদাভাবে পরীক্ষা করা।

- সাধারণত class-এর Public API পরীক্ষা করা হয়।
- Dependency mock করা হয়।
- দ্রুত এবং isolated environment-এ চলে।
- Business logic সঠিকভাবে কাজ করছে কি না যাচাই করে।

**২. Integration Testing**

একাধিক বাস্তব component একসঙ্গে সঠিকভাবে কাজ করছে কি না পরীক্ষা করা।

- EF Core DbContext পরীক্ষা।
- Repository এবং database interaction পরীক্ষা।
- Application ও Infrastructure layer-এর integration পরীক্ষা।
- বাস্তব relational database provider ব্যবহার করা যায়।
    

**৩. Functional Testing**

End User-এর দৃষ্টিকোণ থেকে পুরো system-এর functionality পরীক্ষা করা।

- UI থেকে user workflow পরীক্ষা।
- User-এর expected behavior যাচাই।
- UI testing framework ব্যবহার করা যায়।
- প্রয়োজনে manual testing-ও করা হয়।

## **২. Unit Testing কেন গুরুত্বপূর্ণ?**

Unit Testing-এর প্রধান উদ্দেশ্য:

1. **Bug Detection:** কোডের সমস্যা দ্রুত শনাক্ত করা।
2. **Regression Prevention:** নতুন পরিবর্তনের কারণে পুরোনো functionality নষ্ট হয়েছে কি না যাচাই করা।
3. **Safe Refactoring:** কোড পরিবর্তন করার সময় আত্মবিশ্বাস পাওয়া।
4. **Code Quality:** ভালোভাবে testable code design করতে সাহায্য করে।
5. **Documentation:** Test দেখে বোঝা যায় একটি class-এর Public API কীভাবে ব্যবহার করতে হয়।

### **ভালো Unit Test-এর বৈশিষ্ট্য**

- Isolated — অন্য component-এর ওপর নির্ভরশীল নয়।
- Consistent — বারবার চালালে একই ফলাফল পাওয়া যায়।
- Fast — দ্রুত execute হয়।
- Focused — নির্দিষ্ট behavior পরীক্ষা করে।
- Public API focused — সাধারণত class-এর public methods পরীক্ষা করে।

## **৩. Unit Testing-এর জন্য প্রয়োজনীয় NuGet Packages**

এই মডিউলে তিনটি গুরুত্বপূর্ণ package ব্যবহার করা হয়েছে।

|Package|কাজ|
|---|---|
|xUnit|Unit testing framework|
|Moq|Dependency mock করা|
|Shouldly|Readable assertions লেখা|

উদাহরণ:

```
dotnet add package xunit
dotnet add package Moq
dotnet add package Shouldly
```

### **GloboTicket-এর Unit Testing Demo**

`GetCategoriesListQueryHandler` পরীক্ষা করা হয়েছে।

Handler-এর দুটি dependency রয়েছে:

- `IAsyncRepository<Category>`
- `IMapper`

এগুলো বাস্তব implementation দিয়ে ব্যবহার না করে Mock করা হয়েছে।

**Test execution flow:**

**Arrange**

Mock Repository তৈরি + AutoMapper Configuration

**Act**

Handler-এর Handle() method execute

**Assert**

Result type এবং category count যাচাই

Test Passed

### **দুটি Unit Test-এর উদাহরণ**

**Test 1: GetCategoriesListQueryHandler**

- Mock Repository-তে ৪টি Category রাখা হয়েছে।
    
- Handler execute করা হয়েছে।
    
- Result `CategoryListVM` list কি না পরীক্ষা করা হয়েছে।
    
- মোট Category সংখ্যা ৪ কি না যাচাই করা হয়েছে।
    

**Test 2: CreateCategoryCommandHandler**

- নতুন Category তৈরি করার command পাঠানো হয়েছে।
    
- Handler-এর মাধ্যমে Category add করা হয়েছে।
    
- আগে ৪টি Category ছিল।
    
- নতুন Category যুক্ত হওয়ার পর সংখ্যা ৫ হয়েছে কি না যাচাই করা হয়েছে।
    

এখানে Moq দিয়ে repository-এর behavior simulate করা হয়েছে।

## **৪. Integration Testing — Infrastructure**

এখানে বাস্তব `DbContext` এবং SQLite database ব্যবহার করা হয়েছে।

কেন SQLite?

- Real relational database behavior পরীক্ষা করা যায়।
    
- EF Core migrations apply করা যায়।
    
- In-memory provider-এর পরিবর্তে relational behavior যাচাই করা যায়।
    
- Temporary database ব্যবহার করায় production database পরিবর্তনের ঝুঁকি থাকে না।
    

### **Demo: DbContext Testing**

GloboTicket-এর `SaveChangesAsync()` method পরীক্ষা করা হয়েছে।

এই method-এর দায়িত্ব:

- `CreatedDate` সেট করা।
    
- `CreatedBy` সেট করা।
    

Test execution:

1. Temporary SQLite database তৈরি।
2. Database migration execute।
3. নতুন Event তৈরি।
4. `SaveChangesAsync()` execute।
5. `CreatedBy` value `System` হয়েছে কি না যাচাই।
6. Temporary database delete।

এভাবে বাস্তব DbContext-এর behavior পরীক্ষা করা সম্ভব।

## **৫. Integration Testing — API Controllers**

ASP.NET Core API পরীক্ষা করার জন্য ব্যবহার করা হয়েছে:

`WebApplicationFactory`

NuGet package:

```
dotnet add package Microsoft.AspNetCore.Mvc.Testing
```

### **কীভাবে কাজ করে?**

এখানে `api/category/all` endpoint পরীক্ষা করা হয়েছে।

**WebApplicationFactory**

API Application চালু করে

**Testing Environment**

Original DbContext registration সরানো হয়

**Temporary SQLite Database**

Migration apply এবং seed data তৈরি

**HTTP Client**

GET api/category/all

**Assertions**

HTTP Success + JSON + Expected Data

### **API Integration Test-এ যা যাচাই করা হয়েছে**

1. API সফল response দিচ্ছে কি না।
2. JSON response সঠিকভাবে deserialize হচ্ছে কি না।
3. Response-এর type `CategoryListVM` কি না।
4. Response-এ প্রত্যাশিত data আছে কি না।
5. Test শেষে temporary database delete হচ্ছে কি না।
    

## **৬. তিন ধরনের Testing-এর পার্থক্য**

|বিষয়|Unit Test|Integration Test|Functional Test|
|---|---|---|---|
|Scope|একটি class/method|একাধিক component|সম্পূর্ণ user workflow|
|Database|সাধারণত Mock|Real/Test DB|System-এর বাস্তব workflow|
|Speed|দ্রুত|তুলনামূলক ধীর|তুলনামূলক ধীর|
|Focus|Business logic|Component interaction|User behavior|
|Example|Handler test|DbContext test|Booking workflow test|

## **৭. একজন Senior .NET Developer হিসেবে বাস্তবে কী শিখবেন?**

এই মডিউল থেকে সবচেয়ে গুরুত্বপূর্ণ বিষয় হলো, Clean Architecture শুধু কোডকে আলাদা layer-এ ভাগ করার জন্য নয়; এটি application-কে testable করার জন্যও গুরুত্বপূর্ণ।

আপনার ASP.NET Core CQRS + MediatR + EF Core architecture-এ এই পদ্ধতি প্রয়োগ করতে পারেন।

|Layer|কী Test করবেন|
|---|---|
|Domain|Entity behavior, business rules|
|Application|Command/Query Handler, Validation|
|Infrastructure|EF Core, Repository, Mapping|
|API|Controller, Endpoint, HTTP Response|

### **আপনার Class Booking System-এর জন্য উদাহরণ**

**Unit Tests:**

- Booking Eligibility
- Subscription Calculation
- Dynamic Pricing
- Session Capacity
- Payment Plan Calculation
- Attendee Status
    

**Integration Tests:**

- EF Core Repository
- Booking Save/Update
- Subscription Persistence
- Payment Transaction
- Migration এবং DbContext

**API Integration Tests:**

- Create Booking API
- Get Session API
- Attendee Import API
- Cancel Subscription API
- Payment API

## **৮. Key Takeaways**

**মনে রাখার মতো ৫টি বিষয়**

1. Unit Test দিয়ে Business Logic আলাদাভাবে পরীক্ষা করুন।
2. Moq দিয়ে External Dependencies Mock করুন।
3. Shouldly দিয়ে Readable Assertions লিখুন।
4. Integration Test-এ বাস্তব relational database provider ব্যবহার করুন।
5. WebApplicationFactory দিয়ে API Integration Test করুন।

**আমার পরামর্শ:** আপনার বর্তমান CQRS + MediatR + Dapper/EF Core architecture-এ প্রথমে Application Handler-এর Unit Test তৈরি করুন। এরপর Persistence এবং API-এর Integration Test যুক্ত করুন। এতে নতুন feature বা bug fix করার সময় Regression Risk অনেক কমবে।
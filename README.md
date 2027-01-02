# 💼 sf30-talentbridge

> 30-day Salesforce challenge: building a recruitment app for **TalentBridge**,
> a fictional IT staffing agency in Hyderabad 🇮🇳

![Progress](https://img.shields.io/badge/progress-21%2F30%20days-00A1E0?style=flat-square&logo=salesforce&logoColor=white)
![Org](https://img.shields.io/badge/org-Developer%20Edition-032D60?style=flat-square)
![Week](https://img.shields.io/badge/week%203-complete-2E844A?style=flat-square)

## 🗺️ Progress

| Day | Topic | Status |
|:---:|---|:---:|
| 1 | Meet Your Client: TalentBridge | ✅ |
| 2 | Job Openings | ✅ |
| 3 | Candidates & Applications | ✅ |
| 4 | Rules That Protect the Data | ✅ |
| 5 | Recruiters and Hiring Managers | ✅ |
| 6 | Interview Reminders with Flow | ✅ |
| 7 | Loading Data with Apex | ✅ |
| 8 | Duplicate Candidates | ✅ |
| 9 | Questions the Client Asks | ✅ |
| 10 | The Client Sends the Sheet Again | ✅ |
| 11 | Hitting the Limits | ✅ |
| 12 | Your First Trigger | ✅ |
| 13 | Prove It Works: Test Classes | ✅ |
| 14 | Break-Fix Lab: The Bulk Hire | ✅ |
| 15 | Each Client Sees Only Its Own Jobs | ✅ |
| 16 | When Things Go Wrong | ✅ |
| 17 | Settings the Client Can Change | ✅ |
| 18 | Work in the Background | ✅ |
| 19 | The Night Shift | ✅ |
| 20 | Talking to Other Systems | ✅ |
| 21 | Break-Fix Lab: The Job That Failed Quietly | ✅ |

---

## 📓 Learning log

### 🏢 Day 1 — Meet Your Client: TalentBridge

**🛠️ What I built**
- Set up my free Salesforce org (Developer Edition)
- Set my time zone to Asia/Kolkata 🕐
- Created TalentBridge's first two clients as Accounts: **Nimbus Software** and **Orbit Fintech**

**💡 Learned:** The Account object is the core of the app, because it stores the
client companies that hire through the agency. Jobs and placements will be
linked to these Accounts later.

**⭐ Bonus:** Data storage is in `Setup > Data > Storage Usage`. My Developer Edition
limit is **5 MB data / 20 MB files**. A staffing agency should care because candidate
records and CVs grow fast, extra storage is expensive, and personal data shouldn't
be kept forever.

---
### 📋 Day 2 — Job Openings

**🛠️ What I built**
- Custom object **Job Opening** (`Job_Opening__c`) with its own tab 💼
- `Client__c`: a Lookup to Account, so every job is linked to a client company
- `Status__c`: a picklist (Open / On Hold / Closed) that defaults to Open
- `Min_Experience__c`: a number field for years of experience
- 3 job openings and an **Open Jobs** list view

**💡 Learned:** A Lookup to Account automatically gives each client a related list
of its job openings, so every opening is linked to its client in one place.

**⭐ Bonus:** A field's **label** is what users see on screen and can be changed
anytime. Its **API name** (e.g. `Min_Experience__c`) is what code, formulas and
integrations use, so changing it later can break things.

---
### 🔗 Day 3 — Candidates & Applications

**🛠️ What I built**
- Custom object **Candidate** (`Candidate__c`) with Email, Phone and Total Experience 👤
- Junction object **Application** (`Application__c`) with an auto number `APP-{0000}`
- Two Master-Detail fields on Application: Job Opening and Candidate
- `Stage__c`: a picklist from Applied to Hired / Rejected
- `Applicant Count`: a Roll-Up Summary on Job Opening that counts its applications 📊
- 3 candidates and 3 applications (QA Engineer now shows 2 applicants)

**💡 Learned:** One candidate can apply to many jobs and one job gets many candidates.
Salesforce models this many-to-many link with a junction object that has two
master-detail relationships.

**⭐ Bonus:** I can't add a Roll-Up Summary on Account to count Job Openings because
roll-ups only work on the master side of a master-detail relationship, and
`Client__c` is a lookup.

---
### 🛡️ Day 4 — Validation Rules & Formulas

**🛠️ What I built**
- `Experience_Not_Negative`: a validation rule on Candidate that blocks negative experience 🚫
- `Job_Must_Be_Open`: a validation rule on Application that blocks new applications to closed jobs
- `Meets Experience`: a checkbox formula on Application that compares the candidate's
  experience with the job's minimum ✅

**💡 Learned:** A validation rule's formula describes the error: if it returns TRUE,
the save is blocked. With `__r` a formula can read fields from related records,
like `Job_Opening__r.Status__c`.

**⭐ Bonus:** The closed-job rule uses `ISNEW()` so it only blocks new applications.
Without it, once a client closes a job, recruiters couldn't edit its existing
applications anymore (for example, to mark a candidate as Hired or Rejected).

---
### 🔐 Day 5 — Who Can See and Edit What

**🛠️ What I built**
- A **Hiring Manager** user with the Standard User profile 👤
- Field-Level Security: `Stage__c` is **Read-Only** for Standard User
- **TB Hiring Manager** permission set: Read on Job Opening, Candidate and Application 👀
- **TB Recruiter** permission set: Read, Create and Edit on all three objects,
  plus Edit Access on Stage ✏️
- Tested both with "Login As": Stage was read-only, then editable with TB Recruiter

**💡 Learned:** Permissions in Salesforce only add up. The profile gives the
minimum, and permission sets grant extra access on top. They never take
access away.

**⭐ Bonus:** Admins can log in as any user after enabling it in
`Setup > Login Access Policies`. Companies prefer permission sets because a user
can have only one profile but many permission sets, so access is built from small
reusable blocks instead of one profile for every combination.

---
### ⚡ Day 6 — A Flow That Remembers

**🛠️ What I built**
- **Interview Reminder**: a record-triggered Flow on Application 🔁
- Entry condition: `Stage__c` equals Interview, and it runs only when a record is
  updated to meet the condition
- A **Create Records** element that creates a High-priority Task
  "Schedule interview", due in 2 days (`TODAY() + 2`) 📅
- The task goes to the job's owner (`{!$Record.Job_Opening__r.OwnerId}`), because
  Applications are detail records with no owner of their own
- Tested with Priya's application: the task appeared under Activity, and saving
  again didn't create a duplicate

**💡 Learned:** "Only when a record is updated to meet the condition requirements"
makes the flow run once, when the record changes into the condition, not on
every save. This is also why I ticked Allow Activities on Day 3: without it,
Applications couldn't have tasks.

**⭐ Bonus:** In Debug, Arjun's application (Stage: Applied) didn't meet the entry
condition Stage = Interview, so the flow stopped at the Start and never reached
Create Records.

---
### 🧑‍💻 Day 7 — Loading Data with Apex

**🛠️ What I built**
- Enabled the **Developer Console** and ran Apex in Execute Anonymous
- A first `insert` of 3 candidates that **failed**: Kiran had -1 years and hit my
  Day 4 validation rule 🚫
- A fixed script with `Database.insert(people, false)` that saves the valid rows
  and logs the failed ones
- A **SOQL** query to find the Salesforce Developer job, plus applications created
  only for the saved candidates (Applicant Count is now 3) 📊
- Added Kiran by hand with the corrected value (1 year)

**💡 Learned:** A plain `insert` is all-or-nothing: one bad row rolls back the whole
batch. `Database.insert(records, false)` allows a partial save and returns a
result for every row. Validation rules apply to code too, not just to the UI.

**⭐ Bonus — Incident note:**
> **Incident:** Loading 3 new candidates for Salesforce Developer with Apex failed
> because Kiran Kumar had -1 years of experience, which our validation rule blocks.
> **Why nothing was saved:** a plain `insert` is all-or-nothing, so one bad row rolled
> back the whole batch, including the two valid candidates.
> **Fix:** switched to `Database.insert(records, false)` to save valid rows and log
> failures, created applications only for saved candidates, and added Kiran by hand
> with the corrected value (1 year).

---
### 👯 Day 8 — Duplicate Candidates

**🛠️ What I built**
- A test duplicate: **Priya S** with Priya Sharma's email typed in CAPITALS
- **CandidateDuplicates**: my first reusable Apex class 🧩
  - `byEmail()`: groups candidates in a `Map` by normalized email
  - `duplicateEmails()`: returns a `Set` with only the emails used more than once
- Ran it from Execute Anonymous with a SOQL query: the log showed
  `{priya.sharma@example.com}` once ✅
- Deleted Priya S afterwards, so emails stay unique for Day 10

**💡 Learned:** A class saves logic in the org so it can be reused anywhere, unlike
an anonymous script that runs once. Small methods can build on each other:
`duplicateEmails()` reuses `byEmail()`. And `with sharing` makes the class respect
the running user's record access.

**⭐ Bonus:** `toLowerCase()` and `trim()` normalize emails so "PRIYA@X.COM" and
" priya@x.com " count as the same person, since text comparison is exact.
`duplicateEmails` returns a `Set` because a Set can't hold the same value twice,
so each duplicate email is listed only once.

---
### 🔎 Day 9 — Questions the Client Asks

**🛠️ What I built**
- Answered TalentBridge's 3 Monday questions with **SOQL** in the Query Editor:
  - Open jobs with no applicants → **0 rows** (every open job has applicants)
  - Who's in the Interview stage, for which job and client → child to parent,
    two levels up with `Job_Opening__r.Client__r.Name`
  - Applications per stage → an aggregate query with `COUNT(Id)` and `GROUP BY` in Apex 📊
- A parent-to-children subquery: every job with its applications via `Applications__r`

**💡 Learned:** SOQL reads relationships in both directions. Child to parent uses
`__r.Field`, and parent to children uses a subquery with the child relationship
name. Aggregate queries return `AggregateResult` rows, read with `row.get()`.

**⭐ Bonus:** A bind variable (`:minYears`) passes an Apex value into SOQL as pure
data, so it can't change the query itself. Building a query by joining strings
opens the door to SOQL injection.

---
### 🔄 Day 10 — The Client Sends the Sheet Again

**🛠️ What I built**
- Marked Candidate's **Email** as an **External ID**
- Ran `Database.upsert()` matched on email: Rahul was **updated** (2 → 2.5 years)
  and Meena was **created**, with no duplicates 🔄
- Moved every Applied application for QA Engineer to Screening with one query,
  one loop and a single `update`
- Deleted Meena, found her in the Recycle Bin 🗑️, and restored her with `undelete`
  using a query with `ALL ROWS`

**💡 Learned:** Upsert updates existing records and creates new ones in one step,
matched on an External ID. Normal queries skip deleted records, so `ALL ROWS` is
needed to find them. DML should run once on the whole list, never inside a loop.

**⭐ Bonus:** With two candidates sharing the same email, upsert failed with
`DUPLICATE_EXTERNAL_ID`, because it couldn't tell which record to update.
Marking the External ID as Unique would prevent this from the start.

---
### 🚦 Day 11 — Hitting the Limits

**🛠️ What I built**
- Loaded **301 records** (1 job, 150 candidates, 150 applications) with just
  3 DML statements and no query or DML inside a loop 📦
- Ran a "previous developer's" report with a query inside a loop and hit
  `System.LimitException: Too many SOQL queries: 101` 💥
- Fixed it with a single relationship query (`Candidate__r.Total_Experience__c`):
  **1 of 100** queries used
- Rewrote it a second way with a `Set<Id>` and a `Map<Id, Candidate__c>`:
  **2 of 100** queries used

**💡 Learned:** Salesforce shares its servers, so every transaction has governor
limits, such as 100 SOQL queries. Code that works for 3 records can fail for 150.
Bulkified code never runs a query or DML inside a loop, and a LimitException
can't be caught with try/catch.

**⭐ Bonus:** The Set + Map pattern is needed when records arrive without their
related data and you can't change the original query, as in a trigger's
`Trigger.new`, or when the objects aren't directly related.

---
### 🎯 Day 12 — Your First Trigger

**🛠️ What I built**
- **ApplicationTriggerHandler**: a handler class with the logic, bulk-safe from the start 🧩
  - `blockDuplicates()`: one query plus a `Set` of `Candidate|Job` keys, so a candidate
    can't apply twice for the same job (even two copies in the same batch)
  - `closeFilledJobs()`: closes the job automatically when an application moves to Hired
- **ApplicationTrigger** on `Application__c` (`before insert`, `after update`) that
  only calls the handler
- Tested in the app: Arjun's second application to QA Engineer was blocked 🚫, and
  hiring Priya closed the Salesforce Developer job ✅

**💡 Learned:** Validation rules can't look at other records, but triggers can.
`before` triggers are for checking or blocking records before they're saved, and
`after` triggers are for changes to other objects. `addError()` stops the save and
shows the message to the user.

**⭐ Bonus:** The trigger only routes events to the handler, so the logic lives in a
class that's reusable, testable and easy to maintain. `closeFilledJobs` compares
with `Trigger.oldMap` so it acts only when Stage changes to Hired, not on every
save of an application that was already Hired.

---
### 🧪 Day 13 — Prove It Works: Test Classes

**🛠️ What I built**
- **ApplicationTriggerTest**: a test class with `@TestSetup` data and 3 tests ✅
  - `blocksASecondApplicationForTheSameJob`: the duplicate is blocked with the right message
  - `hiringClosesTheJob`: moving an application to Hired closes the job
  - `handles200ApplicationsAtOnce`: the trigger handles 200 records in one batch
- All 3 tests pass, with high code coverage on `ApplicationTriggerHandler` 📊

**💡 Learned:** Salesforce needs at least 75% test coverage to deploy Apex to
production, but the real value is catching mistakes before the client does. Test
data exists only during the test and is rolled back, and `Test.startTest()` gives
the code under test a fresh set of governor limits.

**⭐ Bonus:** I broke the code on purpose by changing `'Hired'` to `'Offered'`.
`hiringClosesTheJob` failed with "Assertion Failed: Expected: Closed, Actual: Open",
proving the test catches the bug. Then I put it back. 🛠️

---
### 🚨 Day 14 — Break-Fix Lab: The Bulk Hire

**🛠️ What I did**
- **Reproduced** the incident: a teammate's "simplified" `closeFilledJobs` crashed when
  150 applications were marked as Hired in one update 💥
- **Found** two problems: a query and DML inside the loop (not bulk-safe), and the
  missing `oldMap` check (it ran on every save, not just on the change to Hired)
- **Fixed** it by restoring the bulkified Day 12 version
- **Prevented** it with a new test, `hiring150AtOnceClosesTheJob`, so 4 tests now pass ✅

**💡 Learned:** My Day 13 tests passed even with the broken code, because none of them
updated many records at once. Tests only protect what they actually test, so bulk
scenarios need their own tests for both insert and update.

**⭐ Bonus — Incident note:**
> **What failed:** Marking 150 load-test applications as Hired in one update crashed
> with "Too many SOQL queries: 101", and none of the 150 records were saved.
> **Root cause:** A simplified `closeFilledJobs` ran a query and an update inside the
> loop and dropped the `oldMap` check, so it wasn't bulk-safe and ran on every save.
> **Prevention:** I restored the bulkified version and added
> `hiring150AtOnceClosesTheJob`, which fails if anyone reintroduces this bug.

---
### 🔒 Day 15 — Each Client Sees Only Its Own Jobs

**🛠️ What I built**
- Set **Job Opening** to **Private** in Organization-Wide Defaults. Application is
  **Controlled by Parent**, so it inherits access from its job
- An **Apex Sharing Reason**, `Hiring_Manager`, so shares survive owner changes
- A `Hiring_Manager__c` field on Account (Lookup to User), set for Nimbus Software 👤
- **JobSharing**: an Apex class that creates `Job_Opening__Share` records for each
  client's hiring manager, bulk-safe with a Set and a Map
- Tested with "Login As": the hiring manager sees only Nimbus jobs, and Orbit
  Fintech's jobs are hidden 🔒

**💡 Learned:** Sharing in Salesforce starts closed (OWD Private) and is opened
record by record. Every private object gets a `__Share` object, and Apex managed
sharing with a sharing reason gives precise, durable access.

**⭐ Bonus:** `with sharing` makes a class respect the running user's record access,
while `without sharing` ignores it and sees every record. Use `with sharing` by
default for code that acts for a user, and `without sharing` only for system
processes that must work no matter who triggers them.

---
### 🧯 Day 16 — When Things Go Wrong

**🛠️ What I built**
- **Error Log** object (`Error_Log__c`) with auto number `LOG-{00000}`, Source,
  Severity (ERROR / WARN / INFO) and Message 📝
- **ApplicationException**: a custom exception for clear, user-friendly errors
- **Logger** (`without sharing`): saves the error type, message and stack trace
- **StageService.moveAll()**: rejects unknown stages with a clear message, and logs
  failed saves instead of showing a red technical error
- Tested both failures: "Unknown stage: Interviewing" was caught and shown cleanly,
  and an update on a deleted application returned 0 and created **LOG-00001** ✅

**💡 Learned:** Users and developers need different things when something fails: a
clear message for the user and the full technical detail for the developer. Errors
from the caller should be thrown with a clear message, while unexpected save errors
can be caught and logged.

**⭐ Bonus:** Logger is `without sharing` because logging is a system process that
must work for any user, whatever their record access. The log survives because the
catch block handles the error and the transaction ends normally. If the exception
were thrown again, the whole transaction, log included, would roll back.

---
### ⚙️ Day 17 — Settings the Client Can Change

**🛠️ What I built**
- A **Custom Metadata Type**, `Recruiting_Setting__mdt`, with Max Active Applications
  and Stale After Days, plus a **Default** record (1 and 14) ⚙️
- **RecruitingSettings**: reads the setting with `getInstance()`, caches it, and falls
  back to safe defaults if the record is missing
- `limitActiveApplications()` in the trigger handler: one aggregate query counts each
  candidate's active applications and blocks anyone over the limit 🚫
- Tested on a new **Admin Consultant** job: Arjun was blocked with limit 1 and allowed
  after I changed the setting to 2, with **no code changed** ✅

**💡 Learned:** A number in code means a developer every time the client changes their
mind. Custom Metadata moves that decision into configuration that an admin can
change in Setup, and `getInstance()` doesn't use SOQL queries.

**⭐ Bonus:** A Custom Metadata record is metadata, so it deploys from a test org to
production together with the code. A Custom Setting's values are data and must be
re-entered in each org, and a constant means a code change and a new deployment
every time.

---
### ⏳ Day 18 — Work in the Background

**🛠️ What I built**
- A **Profile Score** field on Candidate (0–100) 📊
- **CandidateScoringJob**: a **Queueable** class that scores each candidate
  (+25 each for email, phone, experience and at least one application)
- Ran it by hand with `System.enqueueJob()` and watched it go from Queued to
  Completed in **Setup > Apex Jobs**
- **CandidateTrigger** (`after insert`) that scores new candidates automatically in
  the background ⚙️
- **CandidateScoringJobTest**: proves a complete profile scores 100 and a new
  candidate is scored by the trigger ✅

**💡 Learned:** A Queueable runs in the background, so the user doesn't wait, and it
gets higher governor limits. In tests, async jobs only run when `Test.stopTest()` is
called, which is what lets the test check the result.

**⭐ Bonus:** The trigger runs only after insert because the job itself updates
candidates. With an after update trigger, the job's update would enqueue another
job, and so on, creating an endless chain of jobs.

---
### 🌙 Day 19 — The Night Shift

**🛠️ What I built**
- An **Is Stale** checkbox on Application 🚩
- **StaleApplicationBatch**: one class that is both **Batch Apex** and **Schedulable**
  - `start()`: finds active applications not updated in X days (X comes from
    Custom Metadata, Day 17)
  - `execute()`: flags each chunk of up to 200 records, each in its own transaction
  - `finish()`: wraps up the job
- Tested with Stale After Days = 0: the batch completed in **Setup > Apex Jobs** and
  flagged every active application ✅
- Scheduled it every night at 2 AM with `System.schedule()`, visible in
  **Setup > Scheduled Jobs** ⏰

**💡 Learned:** Batch Apex splits thousands of records into chunks, and every chunk
gets fresh governor limits. Scheduled jobs run in the time zone of the user who
scheduled them, so my Asia/Kolkata setting from Day 1 means 2 AM in India.

**⭐ Bonus:** `0 0 2 * * ?` = seconds 0, minutes 0, hour 2, every day of the month,
every month, no specific weekday: every day at 2:00 AM. Every weekday at 7 AM is
`0 0 7 ? * MON-FRI`. Either the day-of-month or the day-of-week field must always
be `?`.

---
### 🌐 Day 20 — Talking to Other Systems

**🛠️ What I built**
- PIN Code, City and State fields on Candidate 📮
- A **Remote Site Setting** for `https://api.postalpincode.in`, since Salesforce blocks
  calls to unlisted sites
- **PinCodeService**: an HTTP callout to India Post's public API that parses the JSON
  and returns the city and state, with clear errors for bad responses
- Filled Priya's City and State from PIN code 500081 ✅
- **PinCodeServiceTest** with two `HttpCalloutMock` classes: a successful lookup, and
  `"PostOffice":null` throwing `PinCodeException`

**💡 Learned:** Apex can call external services with `HttpRequest` and parse JSON with
`JSON.deserializeUntyped()`. A callout must come before any DML in the same
transaction, and tests can't call real services, so mocks return a fixed answer.

**⭐ Bonus:** A Remote Site Setting only allows the URL, so any password or key would
have to live in the code. A Named Credential stores the URL and the authentication
securely in Setup, adds it to each call automatically, and lets admins rotate keys
without a deploy.

---
### 🔕 Day 21 — Break-Fix Lab: The Job That Failed Quietly

**🛠️ What I did**
- **Reproduced** it: cleared Stale After Days in the Recruiting Setting, ran the batch,
  and found `Attempt to de-reference a null object` in **Setup > Apex Jobs** 💥
- **Found** the line: `Stale_After_Days__c.intValue()` in `start()`, called on an
  empty value
- **Fixed** the cause: `RecruitingSettings` now uses `?.` and `??` to fall back to safe
  defaults when the record or a field is empty, and I restored the value to 14
- **Made failures visible**: `finish()` now reads `AsyncApexJob` and writes an
  Error Log when any batch fails 🔔
- Deleted and re-scheduled the nightly job, since scheduled classes are locked

**💡 Learned:** Background jobs fail quietly, so monitoring has to be built in. A
fallback must cover every way a value can be missing, not only the one you thought
of. `finish()` doesn't run when `start()` fails, so `start()` needs its own protection.

**⭐ Bonus — Incident note:**
> **What failed:** The nightly batch failed in `start()` because an admin left
> Stale After Days empty, so nothing was flagged.
> **Why nobody noticed:** Batch jobs fail in the background; the only trace was a
> "Failed" row in Setup > Apex Jobs, and `finish()` never ran.
> **Prevention:** `RecruitingSettings` now falls back to safe defaults for empty
> values, and `finish()` writes an Error Log whenever a batch fails.

---

📢 Following along on LinkedIn with **#PermiesIntelliSF30**

# Apex Best Practices — Complete Reference

## Governor Limits Quick Reference

| Limit | Synchronous | Asynchronous |
|---|---|---|
| SOQL queries | 100 | 200 |
| DML statements | 150 | 150 |
| Heap size | 6 MB | 12 MB |
| CPU time | 10 s | 60 s |

---

## 1. No SOQL Inside For Loops

**Category:** Governor Limit Safety

Collect IDs into a `Set<Id>` first, then run one query outside the loop. A query inside a loop that iterates over 101+ records throws `"Too many SOQL queries: 101"`.

```apex
// ❌ Bad — query inside loop
for (Contact c : contacts) {
    Account a = [SELECT Name FROM Account WHERE Id = :c.AccountId];
}

// ✅ Good — one query outside loop
Set<Id> accIds = new Set<Id>();
for (Contact c : contacts) accIds.add(c.AccountId);
Map<Id, Account> accMap = new Map<Id, Account>(
    [SELECT Name FROM Account WHERE Id IN :accIds]);
```

---

## 2. No DML Inside For Loops

**Category:** Governor Limit Safety

Build a `List<SObject>` inside the loop, then insert/update/delete the whole list after the loop ends. The limit is 150 DML operations per transaction.

```apex
// ❌ Bad — DML inside loop
for (Account a : Trigger.new) {
    insert new Task(WhatId = a.Id);
}

// ✅ Good — collect and DML once
List<Task> tasksToInsert = new List<Task>();
for (Account a : Trigger.new) {
    tasksToInsert.add(new Task(WhatId = a.Id));
}
insert tasksToInsert;
```

---

## 3. Always Bulkify Your Code

**Category:** Governor Limit Safety / Performance

Never assume `Trigger.new` has only one record. Triggers can fire for up to 200 records at once (e.g., via Data Loader). Always iterate over the full list.

```apex
// ❌ Bad — assumes single record
Case c = Trigger.new.get(0);
c.Description = 'Updated';

// ✅ Good — handles all records
for (Case c : Trigger.new) {
    c.Description = 'Updated';
}
```

---

## 4. Use SOQL For Loop for Large Datasets

**Category:** Governor Limit Safety / Heap

When you only need to iterate results to populate another collection, use the SOQL for loop directly. Salesforce processes results in chunks of 200, keeping heap consumption low — critical when querying thousands of records.

```apex
// ❌ Stores full result set in heap
List<Contact> contacts = [SELECT AccountId FROM Contact WHERE Id IN :idSet];
for (Contact c : contacts) { ... }

// ✅ Chunked — heap stays manageable
Set<Id> accIdSet = new Set<Id>();
for (Contact c : [SELECT AccountId FROM Contact WHERE Id IN :idSet]) {
    accIdSet.add(c.AccountId);
}
```

---

## 5. No Hardcoded IDs (or Names)

**Category:** Maintainability

Record IDs differ between sandboxes and production. Store them in **Custom Labels**, **Custom Metadata**, or a **Constants class** with `public static final` variables.

```apex
// ❌ Bad — hardcoded ID
Id accountId = '0015g000003xABCAAM';

// ✅ Using Custom Label
Id accountId = System.Label.Portal_Account_ID;

// ✅ Dynamic — label name in a variable
String labelName = 'Portal_Account_ID';
String val = Label.get('', labelName, 'en_US');

// ✅ Constants class pattern
public class Constants {
    public static final String ACCOUNT_ID = System.Label.Portal_Account_ID;
}
```

---

## 6. Proper Naming Conventions

**Category:** Maintainability

Names should communicate intent at a glance. Follow these conventions consistently:

| Element | Convention | Example |
|---|---|---|
| Classes | UpperCamelCase | `AccountTriggerHandler` |
| Methods | lowerCamelCase | `updateShippingAddress()` |
| Variables | lowerCamelCase (descriptive) | `taskListToInsert` |
| Constants | SCREAMING_SNAKE_CASE | `PORTAL_ACCOUNT_ID` |
| Maps/Sets | Include type in name | `accountIdToAccountMap`, `contactIdSet` |

```apex
// ❌ Bad
List<Task> t = new List<Task>();
Map<Id, Account> m = new Map<Id, Account>();

// ✅ Good
List<Task> taskListToInsert = new List<Task>();
Map<Id, Account> accountIdToAccountMap = new Map<Id, Account>();
```

---

## 7. One Trigger Per Object — Logic-Less

**Category:** Architecture

There should be exactly one trigger per Salesforce object. That trigger should contain zero business logic — its only job is to call a handler class, passing trigger context variables as parameters. All logic lives in handler and service classes.

Note: `Trigger.new`, `Trigger.old`, `Trigger.newMap`, etc. are only accessible inside a trigger file, which is why you pass them as parameters.

```apex
// CaseTrigger.trigger — logic-less
trigger CaseTrigger on Case (after insert, after update) {
    CaseTriggerHandler.afterInsert(Trigger.new);
}

// CaseTriggerHandler.cls — all logic here
public with sharing class CaseTriggerHandler {
    public static void afterInsert(List<Case> caseList) {
        CaseTaskService.createTasksRelatedToCase(caseList);
    }
}
```

Benefits: predictable execution order, easy debugging, single place to maintain.

---

## 8. Use a Trigger Framework with Custom Metadata

**Category:** Architecture

For enterprise-grade control, use a trigger framework backed by Custom Metadata. Create a `Trigger_Handler__mdt` Custom Metadata Type with:

- `Active__c` — Checkbox to activate/deactivate the trigger
- `Object__c` — EntityDefinition lookup field
- Event-level checkboxes: `After_Insert__c`, `Before_Update__c`, etc.

This lets you turn triggers on/off per object and per event **in production without touching code**.

Access metadata without consuming SOQL limits using the static `getInstance()` method:

```apex
// No SOQL limit consumed — returns all fields including new ones you add later
Trigger_Handler__mdt handler = Trigger_Handler__mdt.getInstance('Case');

if (handler != null && handler.Active__c) {
    if (Trigger.isAfter && Trigger.isInsert && handler.After_Insert__c) {
        CaseTriggerHandler.afterInsert(Trigger.new);
    }
}
```

---

## 9. Prevent Trigger Recursion

**Category:** Architecture

A trigger that updates a record can re-fire itself, causing recursion and CPU limit errors. Use a static Boolean flag in a helper class to allow the trigger to run only once per transaction.

```apex
public class TriggerHelper {
    public static Boolean hasRun = false;
}

trigger AccountTrigger on Account (after update) {
    if (!TriggerHelper.hasRun) {
        TriggerHelper.hasRun = true;
        // your logic here
    }
}
```

---

## 10. Map-Based SOQL Queries

**Category:** Performance

Wrapping a SOQL query in `new Map<Id, SObject>(...)` gives you instant key-set (IDs) and value access (records) without an extra for loop. Use `.keySet()` for IDs and `.values()` for DML input.

```apex
Map<Id, Account> accMap = new Map<Id, Account>(
    [SELECT Id, Name, Industry FROM Account WHERE Id IN :accIds]);

// Get IDs — no extra loop needed
Set<Id> ids = accMap.keySet();

// Get a specific record
Account a = accMap.get(someId);

// DML directly on values
update accMap.values();
```

---

## 11. Use Apex Collections Wisely

**Category:** Performance

Choose the right collection for the job:

- **List** — ordered records, DML input
- **Set** — unique IDs for `WHERE IN` clauses
- **Map** — ID-to-record lookup

Never query the same object twice — consolidate into one query.

```apex
// Collect unique IDs
Set<Id> contactIds = new Set<Id>();
for (Task t : Trigger.new) contactIds.add(t.WhoId);

// One query — reuse across the method
Map<Id, Contact> contactMap = new Map<Id, Contact>(
    [SELECT Id, Email FROM Contact WHERE Id IN :contactIds]);
```

---

## 12. Enforce `with sharing` and User-Mode DML/SOQL

**Category:** Security

Apex runs in system context by default — it ignores CRUD, FLS, and sharing rules unless you enforce them explicitly.

- Declare every class `with sharing` unless there is a documented reason not to
- Run DML in user mode to enforce object and field permissions
- Run SOQL with `WITH USER_MODE` (API v56+) to enforce FLS and sharing

```apex
// Class declaration
public with sharing class AccountService { }

// DML in user mode
insert as user taskListToInsert;

// Database method in user mode (recommended — allows partial success)
List<Database.SaveResult> results =
    Database.insert(taskListToInsert, false, AccessLevel.USER_MODE);

// SOQL in user mode
List<Case> cases = [SELECT Id, Subject FROM Case
                    WHERE Id IN :caseIds WITH USER_MODE];
```

---

## 13. Prevent SOQL Injection in Dynamic Queries

**Category:** Security

Always escape user-provided input before using it in dynamic SOQL.

```apex
// ❌ Vulnerable to SOQL injection
String query = 'SELECT Id FROM Account WHERE Name = \'' + userInput + '\'';

// ✅ Safe
String safeInput = String.escapeSingleQuotes(userInput);
String query = 'SELECT Id FROM Account WHERE Name = \'' + safeInput + '\'';
```

---

## 14. Use Database DML Methods

**Category:** Error Handling

`Database.insert(records, false)` allows partial saves. Process `SaveResult` objects per record to capture and log individual failures without failing the entire transaction.

```apex
List<Database.SaveResult> results =
    Database.insert(recordList, false, AccessLevel.USER_MODE);

List<Error_Log__c> errors = new List<Error_Log__c>();
for (Integer i = 0; i < results.size(); i++) {
    if (!results[i].isSuccess()) {
        Database.Error err = results[i].getErrors()[0];
        errors.add(new Error_Log__c(
            Message__c = err.getMessage(),
            Record_Id__c = recordList[i].Id
        ));
    }
}
if (!errors.isEmpty()) insert errors;
```

---

## 15. Exception Handling in All Apex Code

**Category:** Error Handling

Wrap all DML, SOQL, and callouts in `try-catch-finally` blocks. Catch specific exception types before the generic `Exception`. Log errors to a custom object or platform event so the team is notified.

```apex
try {
    insert taskListToInsert;
} catch (DmlException e) {
    for (Integer i = 0; i < e.getNumDml(); i++) {
        System.debug('DML Error: ' + e.getDmlMessage(i));
        // Insert into Error_Log__c object
    }
} catch (Exception e) {
    System.debug('Unexpected error: ' + e.getMessage());
} finally {
    System.debug('DML attempt complete');
}
```

---

## 16. Write Meaningful Test Cases

**Category:** Testing

75% coverage is the deployment floor, not the goal. A good test class covers:

- Bulk scenarios (200 records)
- Positive flows (expected success)
- Negative flows (expected failure, null fields)
- Profile/permission-based scenarios using `System.runAs()`

```apex
@isTest
private class CaseTriggerTest {

    @TestSetup
    static void makeData() {
        List<Case> cases = new List<Case>();
        for (Integer i = 0; i < 200; i++)
            cases.add(new Case(Subject = 'Test ' + i, Status = 'New', Origin = 'Web'));
        insert cases;
    }

    @isTest
    static void testBulkTaskCreation() {
        Test.startTest();
        List<Case> cases = [SELECT Id FROM Case];
        // Assert that tasks were created for all 200 cases
        Test.stopTest();
        System.assertEquals(200, [SELECT COUNT() FROM Task]);
    }
}
```

---

## 17. Use `System.runAs()` in Test Classes

**Category:** Testing

Run tests as specific user profiles to verify that security settings work correctly. Confirms that restricted users cannot access or modify records they shouldn't.

```apex
@isTest
static void testAsRestrictedUser() {
    Profile p = [SELECT Id FROM Profile WHERE Name = 'Read Only' LIMIT 1];
    User testUser = new User(
        Alias = 'tuser', Email = 'test@test.com',
        ProfileId = p.Id, Username = 'test_' + DateTime.now().getTime() + '@test.com',
        LastName = 'Test', TimeZoneSidKey = 'Asia/Kolkata',
        LocaleSidKey = 'en_IN', EmailEncodingKey = 'UTF-8', LanguageLocaleKey = 'en_US'
    );
    insert testUser;

    System.runAs(testUser) {
        // Assert that restricted operations throw exceptions
    }
}
```

---

## 18. Never Use Dummy Code Coverage

**Category:** Testing

Do not create fake methods filled with `i++` increments to inflate line count and coverage percentage. This hides real gaps in test quality, misleads the team, and gives false confidence at deployment.

If real code isn't being covered, investigate why — look at uncovered branches, exception blocks, and null checks. Fix the test, not the coverage number.

---

## 19. Never Use `SeeAllData=true`

**Category:** Testing

Using `@isTest(SeeAllData=true)` makes your test dependent on org data that may not exist in other sandboxes or production. This causes test failures at deployment for no apparent reason.

Always create your own test data in `@TestSetup` or test utility classes.

```apex
// ❌ Bad
@isTest(SeeAllData=true)
private class BadTestClass { }

// ✅ Good — create your own data
@isTest
private class GoodTestClass {
    @TestSetup
    static void makeData() {
        insert new Account(Name = 'Test Account');
    }
}
```

---

## 20. Always Apply Filters in SOQL Queries

**Category:** Query Design / Large Data Sets

Before writing any SOQL query, ask: can I reduce the record set with a WHERE clause? Use indexed fields for filters. Prefer `=` and `IN` over `LIKE` — LIKE forces a full table scan. Apply `LIMIT` when you know the maximum expected record count.

```apex
// ❌ Avoid — LIKE causes full scan on large datasets
[SELECT Id FROM Case WHERE CaseNumber LIKE '%00001%']

// ✅ Prefer — indexed field, equality filter
[SELECT Id FROM Case WHERE Id IN :caseIdSet]
[SELECT Id FROM Case WHERE Status = 'New' AND Origin = 'Web' LIMIT 2000]
```

---

## 21. Use the Limits Apex Class

**Category:** Performance / Governor Limits

Monitor governor limit consumption before performing expensive operations, especially in complex classes combining multiple DMLs and SOQLs.

```apex
System.debug('SOQL used: ' + Limits.getQueries() + ' / ' + Limits.getLimitQueries());
System.debug('DML used: ' + Limits.getDmlStatements() + ' / ' + Limits.getLimitDmlStatements());
System.debug('Heap: ' + Limits.getHeapSize() + ' / ' + Limits.getLimitHeapSize());

// Guard before a risky operation
if ((Limits.getLimitQueries() - Limits.getQueries()) > 0) {
    // Safe to run another SOQL
}
```

---

## 22. Use Async Apex Where Appropriate

**Category:** Performance

Ask one question before writing synchronous code: "Does the user need this result immediately?" If not, move it to async for higher governor limits and better UX.

| Type | Use when |
|---|---|
| `@future` | Simple callouts, fire-and-forget |
| `Queueable` | Need chaining or stateful logic |
| `Batchable` | Processing large data volumes (millions of records) |
| `Schedulable` | Timed/recurring jobs |

```apex
// Future — for callouts
@future(callout=true)
public static void sendToExternalSystem(Set<Id> ids) { }

// Queueable — chainable
public class MyJob implements Queueable {
    public void execute(QueueableContext ctx) { }
}
System.enqueueJob(new MyJob());

// Batch — large data volumes
public class MyBatch implements Database.Batchable<SObject> {
    public Database.QueryLocator start(Database.BatchableContext bc) {
        return Database.getQueryLocator([SELECT Id FROM Account]);
    }
    public void execute(Database.BatchableContext bc, List<Account> scope) { }
    public void finish(Database.BatchableContext bc) { }
}
Database.executeBatch(new MyBatch(), 200);
```

---

## 23. Avoid Nested For Loops

**Category:** Performance

A loop inside a loop scales quadratically — 200 outer × 200 inner = 40,000 iterations, consuming CPU time fast. Replace the inner loop with a Map built before the outer loop.

```apex
// ❌ Bad — nested loops, O(n²)
for (Account a : accounts) {
    for (Contact c : contacts) {
        if (c.AccountId == a.Id) {
            // process
        }
    }
}

// ✅ Good — Map replaces inner loop, O(n)
Map<Id, List<Contact>> accToContactsMap = new Map<Id, List<Contact>>();
for (Contact c : contacts) {
    if (!accToContactsMap.containsKey(c.AccountId))
        accToContactsMap.put(c.AccountId, new List<Contact>());
    accToContactsMap.get(c.AccountId).add(c);
}
for (Account a : accounts) {
    List<Contact> related = accToContactsMap.get(a.Id);
}
```

---

## 24. Balance Clicks vs Code — Declarative First

**Category:** Solution Design

Before writing Apex, always ask: can this be achieved with a declarative tool?

**Try these first (in order of preference):**
1. Flow (Record-Triggered Flow)
2. Validation Rules
3. Formula Fields
4. Page Layouts / Record Types
5. Sharing Rules / OWD

Only write Apex when declarative tools genuinely cannot meet the requirement. If using Flow for automation, test it with a bulk load of 200 records to confirm it scales.

---

## 25. Use Custom Metadata / Custom Settings for Configuration

**Category:** Maintainability

Store feature flags, thresholds, and environment-specific config in Custom Metadata Types (deployable) or Custom Settings (runtime-configurable). Both are queryable without consuming SOQL limits.

```apex
// Custom Metadata — no SOQL limit consumed
My_Config__mdt config = My_Config__mdt.getInstance('Default');
Integer threshold = (Integer) config.Threshold__c;

// Custom Setting — hierarchy type, user/profile/org level
My_Setting__c setting = My_Setting__c.getInstance(UserInfo.getUserId());
Boolean isEnabled = setting.Feature_Enabled__c;
```

---

## 26. Modular, Reusable Code

**Category:** Maintainability

Break large methods into smaller, single-purpose methods. Keep triggers thin — business logic belongs in handler and service classes. This makes unit testing, debugging, and future changes much easier.

```apex
// ✅ Trigger stays thin
trigger CaseTrigger on Case (after insert) {
    CaseTriggerHandler.afterInsert(Trigger.new);
}

// ✅ Handler delegates to focused service classes
public class CaseTriggerHandler {
    public static void afterInsert(List<Case> cases) {
        CaseTaskService.createFollowUpTasks(cases);
        CaseEscalationService.checkEscalation(cases);
    }
}
```

---

## 27. Proper Code Indentation

**Category:** Code Quality

Clean indentation is the first thing a senior developer checks in a code review. Unindented code is often rejected before the reviewer even checks functionality.

- **VS Code:** `Ctrl+A` → `Format Document`
- **Developer Console:** `Ctrl+A` → `Edit` → `Fix Indentation`

Build the habit of indenting as you type. Configure your IDE to auto-format on save.

---

## 28. Class-Level and Method-Level Comments

**Category:** Code Quality

Every class and method should have a standard header comment block. Install the **Salesforce Documenter** extension in VS Code — it auto-generates headers on save and via right-click `Insert Apex Method Header`.

**Class-level header:**

```apex
/**
 * @description    Handler class for Case trigger — creates follow-up tasks on insert
 * @author         Raj
 * @created        2025-11-01
 * @lastModified   2026-04-05
 * @testClass      CaseTriggerHandlerTest
 *
 * Version History:
 * Version  Date        Author  Description             User Story
 * v0.1     2025-11-01  Raj     Initial version         US-1042
 * v0.2     2026-01-15  Raj     Added escalation logic  US-1189
 */
public with sharing class CaseTriggerHandler { }
```

**Method-level header:**

```apex
/**
 * @description    Creates follow-up tasks for newly inserted cases
 * @author         Raj
 * @created        2025-11-01
 * @param          caseList  List of newly inserted Case records
 * @return         void
 */
public static void createFollowUpTasks(List<Case> caseList) { }
```

Inline comments should explain *why* code exists, not just what it does.

---

## Consolidated Checklist

| # | Practice | Category |
|---|---|---|
| 1 | No SOQL inside for loops | Governor limit |
| 2 | No DML inside for loops | Governor limit |
| 3 | Always bulkify code | Governor limit |
| 4 | Use SOQL for loop for large datasets | Governor limit / Heap |
| 5 | No hardcoded IDs — use Custom Labels/Metadata | Maintainability |
| 6 | Proper naming conventions | Maintainability |
| 7 | One trigger per object — logic-less | Architecture |
| 8 | Trigger framework with Custom Metadata control | Architecture |
| 9 | Prevent trigger recursion — static Boolean flag | Architecture |
| 10 | Map-based SOQL queries | Performance |
| 11 | Use Apex collections wisely | Performance |
| 12 | `with sharing` + user-mode DML/SOQL | Security |
| 13 | Prevent SOQL injection in dynamic queries | Security |
| 14 | Use `Database` DML methods with `SaveResult` | Error handling |
| 15 | Exception handling (try-catch-finally) everywhere | Error handling |
| 16 | Meaningful test cases (bulk + positive + negative) | Testing |
| 17 | Use `System.runAs()` | Testing |
| 18 | No dummy code coverage | Testing |
| 19 | No `SeeAllData=true` | Testing |
| 20 | Always apply WHERE filters in SOQL | Query design |
| 21 | Use Limits class to monitor governor usage | Performance |
| 22 | Use async Apex where result isn't needed now | Performance |
| 23 | Avoid nested for loops — use Maps | Performance |
| 24 | Declarative first — clicks before code | Solution design |
| 25 | Custom Metadata/Settings for config values | Maintainability |
| 26 | Modular, reusable code — small focused methods | Maintainability |
| 27 | Proper code indentation | Code quality |
| 28 | Class + method header comments with version history | Code quality |

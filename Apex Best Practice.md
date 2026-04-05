# ✅ Apex Best Practices 

## 📌 Quick Reference Checklist

| # | Best Practice | Key Rule |
|---|---|---|
| 1 | No Hard-Coded IDs | Use Custom Labels or Constants class |
| 2 | Bulkify Code | Always handle collections, never single records |
| 3 | No DML in For Loop | Collect in list → DML outside loop |
| 4 | No SOQL in For Loop | Pre-fetch with Maps or use relationship queries |
| 5 | Naming Conventions | UpperCamelCase (class), lowerCamelCase (method/var), SCREAMING_SNAKE (constant) |
| 6 | SOQL For Loop | Use when only populating another collection |
| 7 | Map-Based SOQL | Store query results in Map for easy ID-based access |
| 8 | One Trigger Per Object | Use handler pattern to delegate logic |
| 9 | Exception Handling | Try-catch all DML operations |
| 10 | Meaningful Test Classes | Positive + Negative + Bulk scenarios |
| 11 | `with sharing` | Always declare explicitly on every class |
| 12 | Monitor `Limits` Class | Debug governor limit consumption during development |  

---

## 1. 🚫 Do Not Hard-Code IDs (or Any Static Values)

### Why?
Record IDs differ across sandboxes, scratch orgs, and production. Hard-coded IDs cause **"Record Not Found"** errors when code is deployed to another environment.

### ❌ What NOT to do:
```apex
Id recordId = '0013X000002pLm5QAE'; // Hard-coded — breaks in other orgs
```

### ✅ Option A — Custom Labels (Most Common):
```apex
Id recordId = System.Label.Portal_Account_ID;
```

### ✅ Option B — Dynamic Label Access (Newer Method):
```apex
String labelName = 'Portal_Account_ID';
String value = System.Label.get('', labelName, 'en_US');
// Parameters: (namespace, label name, language code)
```

### ✅ Option C — Constants Class:
```apex
public class Constants {
    public static final String ACCOUNT_ID = System.Label.Portal_Account_ID;
    public static final String PORTAL_PROFILE_ID = System.Label.Portal_Profile_ID;
}

// Usage anywhere in code:
String accId = Constants.ACCOUNT_ID;
```

### 💡 Key Notes:
- Custom Labels **always return String** type — even if value is an ID or Number
- To create: Setup → Custom Labels → New
- Supports **multi-language translation** via Translation Workbench
- Language code reference: `en_US` (English), `ja` (Japanese), `de` (German)
- Constants class centralizes all labels — change in one place, reflects everywhere

---

## 2. 📦 Always Bulkify Your Code

### Why?
Triggers fire for up to **200 records at once** (e.g., via Data Loader, API). Code written for a single record will fail or behave incorrectly on bulk operations.

### ❌ Not Bulkified:
```apex
trigger CaseTrigger on Case (before insert) {
    Case c = Trigger.new.get(0); // Only handles FIRST record — rest ignored!
    c.Description = 'Set from trigger';
}
```

### ✅ Bulkified:
```apex
trigger CaseTrigger on Case (before insert) {
    for (Case caseRecord : Trigger.new) {
        caseRecord.Description = 'Set from trigger'; // Handles ALL records
    }
}
```

### 💡 Key Notes:
- Applies to **triggers, helper classes, batch classes, future methods, queueables**
- Always design methods to **accept collections** (List/Set/Map), not single records
- Applies even to Apex classes called from integrations or API

---

## 3. 🔁 Avoid DML Inside For Loop

### Governor Limit: Max **150 DML statements** per transaction

### ❌ Wrong — DML inside loop:
```apex
for (Case caseRecord : caseList) {
    Task t = new Task(
        Subject = caseRecord.Subject,
        WhatId = caseRecord.Id,
        Status = 'New',
        Priority = 'High'
    );
    insert t; // ❌ Each iteration = 1 DML → hits 150 limit fast
}
```

### ✅ Correct — Collect first, then single DML:
```apex
List<Task> taskListToInsert = new List<Task>();

for (Case caseRecord : caseList) {
    Task t = new Task(
        Subject   = caseRecord.Subject,
        WhatId    = caseRecord.Id,
        Status    = 'New',
        Priority  = 'High',
        ActivityDate = Date.today().addDays(7)
    );
    taskListToInsert.add(t); // Collect in list
}

insert taskListToInsert; // ✅ Single DML outside loop
```

### 💡 Key Notes:
- Same rule applies to **update, delete, upsert, undelete** operations
- Always: **collect inside loop → DML outside loop**
- Error thrown: `System.LimitException: Too many DML statements: 151`

---

## 4. 🔍 Avoid SOQL Query Inside For Loop

### Governor Limit: Max **100 SOQL queries** per transaction

### ❌ Wrong — SOQL inside loop:
```apex
for (Contact contactRecord : contactList) {
    // New query fires for EVERY contact — hits 100 limit fast
    Account acc = [SELECT Id, Name FROM Account WHERE Id = :contactRecord.AccountId];
    System.debug(acc.Name);
}
```

### ✅ Option A — Relationship Query (Related Objects):

**Child-to-Parent:**
```apex
for (Contact c : [SELECT Id, Name, Account.Name, Account.Phone FROM Contact]) {
    System.debug(c.Account.Name); // No extra query needed
}
```

**Parent-to-Child (Subquery):**
```apex
for (Account acc : [SELECT Id, Name, (SELECT Id, LastName FROM Contacts) FROM Account]) {
    List<Contact> relatedContacts = acc.Contacts;
}
```

### ✅ Option B — Map Pattern (For Unrelated/Indirectly Related Objects):
```apex
// Step 1: Collect relationship field values into a Set
Set<String> customerIdSet = new Set<String>();
for (External_Orders__c ord : orderList) {
    customerIdSet.add(ord.Customer_ID__c);
}

// Step 2: ONE query → store in Map
Map<String, External_Customers__c> customerMap = new Map<String, External_Customers__c>();
for (External_Customers__c cust : [
    SELECT Id, Name, Phone, Customer_ID__c
    FROM External_Customers__c
    WHERE Customer_ID__c IN :customerIdSet
]) {
    customerMap.put(cust.Customer_ID__c, cust);
}

// Step 3: Use Map inside loop — zero SOQL
for (External_Orders__c ord : orderList) {
    if (customerMap.containsKey(ord.Customer_ID__c)) {
        External_Customers__c cust = customerMap.get(ord.Customer_ID__c);
        System.debug('Customer: ' + cust.Name);
    }
}
```

### 💡 Key Notes:
- Error thrown: `System.LimitException: Too many SOQL queries: 101`
- Map key = the **field that defines the relationship** between the two objects
- If one parent can have **multiple children**, use `Map<Id, List<Child__c>>`

---

## 5. 🏷️ Naming Conventions

### Convention Table:

| Element | Convention | Example |
|---|---|---|
| Class | UpperCamelCase | `AccountTriggerHandler` |
| Trigger | UpperCamelCase | `CaseTrigger` |
| Method | lowerCamelCase | `updateShippingAddress()` |
| Variable | lowerCamelCase | `taskListToInsert` |
| Constant | SCREAMING_SNAKE_CASE | `ACCOUNT_RECORD_TYPE_ID` |
| Test Class | UpperCamelCase + Test | `AccountServiceTest` |

### ❌ Bad Naming:
```apex
String fn;           // What is fn?
List<Account> acc;   // Not clear it's a list
Id x = someId;       // x means nothing
void doStuff() {}    // What stuff?
```

### ✅ Good Naming:
```apex
String firstName;
List<Account> accountListToUpdate;
Id defaultAccountId;
void updateShippingAddress(List<Account> accountList) {}
```

### For Loop Variables:
```apex
// ❌
for (Case c : caseList) { }

// ✅
for (Case caseRecord : caseList) { }
for (Contact contactRecord : contactList) { }
```

### Collections Naming Tips:
```apex
List<Task>         taskListToInsert
List<Account>      accountListToUpdate
Set<Id>            contactIdSet
Map<Id, Account>   accountIdMap
Map<String, List<Order__c>> customerIdToOrdersMap
```

### Brace Style — Pick One, Stay Consistent:
```apex
// Style A (same line)
if (condition) {
    // logic
} else {
    // logic
}

// Style B (new line) — either is fine, don't mix both
if (condition)
{
    // logic
}
```

---

## 6. 🔄 Utilize SOQL For Loop (Heap Size Optimization)

### When to use:
When you **only need to iterate** over query results to populate another collection — no need to store the entire result set in a variable.

### ❌ Wastes Heap Memory:
```apex
// Full result set stored in memory — heap consumed
List<Contact> contactList = [SELECT Id, AccountId FROM Contact WHERE Id IN :contactIds];
Set<Id> accountIdSet = new Set<Id>();
for (Contact c : contactList) {
    accountIdSet.add(c.AccountId);
}
// contactList is now unused but still occupies heap
```

### ✅ SOQL For Loop — Memory Efficient:
```apex
Set<Id> accountIdSet = new Set<Id>();
for (Contact c : [SELECT AccountId FROM Contact WHERE Id IN :contactIds]) {
    accountIdSet.add(c.AccountId);
    // Results are chunked (200 at a time) internally — no heap spike
}
```

### 💡 Key Notes:
- Results processed in **chunks of 200** internally by the platform
- Prevents `System.LimitException: Apex heap size too large`
- Use when: query → for loop → populate map/list/set → no other use of query result
- Don't use when: you need the query result variable later for other operations

---

## 7. 🗺️ Utilize Map-Based SOQL Queries

### Why?
Storing query results in a **Map** gives you immediate ID-based access — avoiding extra for loops, additional queries, and unnecessary variables.

### Standard Pattern:
```apex
// ✅ Map-based query — one line, instant ID access
Map<Id, Account> accountIdMap = new Map<Id, Account>(
    [SELECT Id, Name, Phone, Industry FROM Account WHERE Industry != null]
);

// Get all IDs — no extra loop
Set<Id> accountIds = accountIdMap.keySet();

// Get a specific record by ID
Account acc = accountIdMap.get(someAccountId);

// Get list for DML
List<Account> accountsForDml = accountIdMap.values();
update accountsForDml; // ✅ DML accepts list, not map
```

### Real-World Usage in Trigger:
```apex
trigger ContactTrigger on Contact (after insert) {
    // Collect Account IDs from new contacts
    Set<Id> accountIds = new Set<Id>();
    for (Contact c : Trigger.new) {
        if (c.AccountId != null) accountIds.add(c.AccountId);
    }

    // Map-based query — fetch parent accounts
    Map<Id, Account> accountMap = new Map<Id, Account>(
        [SELECT Id, Name, Industry FROM Account WHERE Id IN :accountIds]
    );

    // Use map in logic
    for (Contact c : Trigger.new) {
        Account parentAcc = accountMap.get(c.AccountId);
        if (parentAcc != null) {
            System.debug('Related Account Industry: ' + parentAcc.Industry);
        }
    }
}
```

### 💡 Key Notes:
- `new Map<Id, SObject>(query)` — auto-maps record ID to record
- `.keySet()` → `Set<Id>` of all record IDs
- `.values()` → `List<SObject>` of all records
- `.get(id)` → single record lookup
- Always use Map when you'll need **ID-based lookup** later in code

---

## 8. ⚡ One Trigger Per Object

### Why?
Multiple triggers on the same object have **no guaranteed execution order** — leads to unpredictable behavior, race conditions, and hard-to-debug issues.

### Rule:
> One trigger per object. All events handled inside it. Logic delegated to handler class.

### ✅ Recommended Pattern — Thin Trigger + Handler Class:

**Trigger (thin — no business logic):**
```apex
trigger CaseTrigger on Case (
    before insert, before update, before delete,
    after insert, after update, after delete, after undelete
) {
    CaseTriggerHandler handler = new CaseTriggerHandler();

    if (Trigger.isBefore) {
        if (Trigger.isInsert)  handler.beforeInsert(Trigger.new);
        if (Trigger.isUpdate)  handler.beforeUpdate(Trigger.new, Trigger.oldMap);
    }
    if (Trigger.isAfter) {
        if (Trigger.isInsert)  handler.afterInsert(Trigger.new);
        if (Trigger.isUpdate)  handler.afterUpdate(Trigger.new, Trigger.oldMap);
    }
}
```

**Handler Class (all logic here):**
```apex
public class CaseTriggerHandler {
    public void beforeInsert(List<Case> newCases) {
        // logic here
    }
    public void afterInsert(List<Case> newCases) {
        // logic here
    }
    public void beforeUpdate(List<Case> newCases, Map<Id, Case> oldCaseMap) {
        // logic here
    }
}
```

### Benefits:
| Benefit | Explanation |
|---|---|
| Controlled execution order | All logic in one place, sequenced by you |
| Easy to maintain | One file to open for any Case trigger logic |
| Easy to debug | No hunting across multiple trigger files |
| Easy to test | One handler class to write test methods for |

---

## 9. 🛡️ Exception Handling

### Why?
Unhandled exceptions crash entire transactions and give poor UX. Proper handling allows graceful failure and logging.

### Basic Pattern:
```apex
try {
    insert accountList;
} catch (DmlException e) {
    System.debug('DML Error: ' + e.getMessage());
    // Optionally: log to custom object, Platform Event, or custom logger
}
```

### Multiple Exception Types:
```apex
try {
    Account acc = [SELECT Id FROM Account WHERE Id = :someId LIMIT 1];
    update acc;
} catch (QueryException e) {
    System.debug('Query failed: ' + e.getMessage());
} catch (DmlException e) {
    System.debug('DML failed: ' + e.getMessage());
} catch (Exception e) {
    System.debug('Unexpected error: ' + e.getMessage());
}
```

### Custom Exception Class:
```apex
public class AccountServiceException extends Exception {}

// Usage:
if (accountList.isEmpty()) {
    throw new AccountServiceException('Account list cannot be empty');
}
```

---

## 10. ✅ Write Meaningful Test Classes

### Rules:
- Salesforce requires **75% code coverage** for deployment (aim for 90%+)
- Coverage % alone is not enough — test **behavior**, not just lines
- Every test class should cover: **Positive + Negative + Bulk** scenarios

### Template:
```apex
@isTest
private class CaseTriggerHandlerTest {

    @testSetup
    static void setupData() {
        // Shared test data for all test methods
        Case c = new Case(Subject = 'Test Case', Status = 'New', Priority = 'High');
        insert c;
    }

    @isTest
    static void testPositiveCase() {
        Case c = [SELECT Id, Description FROM Case LIMIT 1];
        System.assertNotEquals(null, c.Description, 'Description should be set');
    }

    @isTest
    static void testNegativeCase() {
        // Test with invalid/missing data
        try {
            insert new Case(); // Missing required fields
            System.assert(false, 'Should have thrown exception');
        } catch (DmlException e) {
            System.assert(e.getMessage().contains('Required fields'), 'Wrong error');
        }
    }

    @isTest
    static void testBulkCase() {
        // Always test with 200 records
        List<Case> bulkCases = new List<Case>();
        for (Integer i = 0; i < 200; i++) {
            bulkCases.add(new Case(Subject = 'Bulk Case ' + i, Status = 'New'));
        }
        insert bulkCases;
        System.assertEquals(200, [SELECT COUNT() FROM Case WHERE Subject LIKE 'Bulk%']);
    }
}
```

### 💡 Key Notes:
- Use `@testSetup` for reusable data — runs once, all methods share it
- Use `System.assertEquals` / `System.assertNotEquals` to validate behavior
- Use `Test.startTest()` / `Test.stopTest()` to reset governor limits in tests
- Never use `seeAllData = true` unless absolutely necessary

---

## 11. 🔐 Use `with sharing` / `without sharing` Explicitly

### Why?
Without explicit declaration, sharing behavior is **inherited** — unpredictable. Always be intentional.

| Keyword | Behavior |
|---|---|
| `with sharing` | Respects current user's sharing rules (recommended default) |
| `without sharing` | Bypasses sharing — use only for system-level operations |
| `inherited sharing` | Inherits from calling class — useful for service classes |

```apex
// Default for most classes
public with sharing class AccountService {
    public static List<Account> getAccounts() {
        return [SELECT Id, Name FROM Account]; // Only returns records user can see
    }
}

// For admin/migration operations only
public without sharing class DataMigrationService {
    // Can see all records regardless of sharing
}

// For utility/helper classes
public inherited sharing class QueryHelper {
    // Adopts sharing context of whoever calls it
}
```

---

## 12. 📊 Monitor Governor Limits — `Limits` Class

### Why?
Proactively check how close you are to limits during development and debugging.

```apex
// In Developer Console / Debug Logs
System.debug('=== Governor Limit Status ===');
System.debug('SOQL Queries  : ' + Limits.getQueries()        + ' / ' + Limits.getLimitQueries());
System.debug('DML Statements: ' + Limits.getDmlStatements()  + ' / ' + Limits.getLimitDmlStatements());
System.debug('DML Rows      : ' + Limits.getDmlRows()        + ' / ' + Limits.getLimitDmlRows());
System.debug('Heap Size     : ' + Limits.getHeapSize()       + ' / ' + Limits.getLimitHeapSize());
System.debug('CPU Time      : ' + Limits.getCpuTime()        + ' / ' + Limits.getLimitCpuTime());
System.debug('Future Calls  : ' + Limits.getFutureCalls()    + ' / ' + Limits.getLimitFutureCalls());
```

### Key Governor Limits (Sync Transaction):

| Resource | Limit |
|---|---|
| SOQL Queries | 100 |
| SOQL Rows Returned | 50,000 |
| DML Statements | 150 |
| DML Rows | 10,000 |
| Heap Size | 6 MB |
| CPU Time | 10,000 ms |
| Future Method Calls | 50 |
| Callouts | 100 |

---

## 🎯 Interview Quick-Fire Answers

**Q: Why should we not hard-code IDs in Apex?**
> IDs differ between sandboxes and production. Hard-coded IDs cause record-not-found errors during deployment. Use Custom Labels or Constants class instead.

**Q: What is bulkification?**
> Writing code that handles multiple records efficiently, typically using collections (List/Map/Set) and processing all records in a single transaction instead of one at a time.

**Q: Why avoid SOQL/DML inside for loops?**
> Governor limits — max 100 SOQL queries and 150 DML statements per transaction. Loops multiply these operations and quickly hit the limits.

**Q: What is a SOQL for loop and when do you use it?**
> Placing a SOQL query directly as the iterable in a for loop. Salesforce processes results in chunks of 200, reducing heap usage. Use it when you only need to iterate results to populate another collection.

**Q: Why one trigger per object?**
> Salesforce doesn't guarantee execution order of multiple triggers on the same object. One trigger gives full control over execution flow, easier debugging, and better maintainability.

**Q: What naming convention do you follow?**
> Classes: UpperCamelCase. Methods/Variables: lowerCamelCase. Constants: SCREAMING_SNAKE_CASE. All names should be meaningful and describe their purpose.

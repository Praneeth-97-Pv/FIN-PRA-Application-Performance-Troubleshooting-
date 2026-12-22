# FIN-PRA Application — Performance Troubleshooting and Resolution

**Project:** FIN-PRA Banking Application — PLAM

**Case:** P1 Troubleshooting | ServiceNow server-side performance

> Practice case study using sample banking tables and mock test records. No live FIN-PRA execution or production performance measurements are represented.

## 1. Problem and Business Impact

FIN-PRA is used to review pending cases and their risk details. When the review team opens the worklist, the application reads each case and displays its risk tier. As the number of cases increases, the page takes longer to open.

The first thing to check is whether the delay is coming from the browser, the server script or the database. In this example, the script reads the risk profile again for each case. That creates unnecessary database calls and slows the page down.

### What we are trying to fix

Load the same cases and the same risk details using fewer queries. We are not changing an approval, risk decision, account balance or user access. Only the way the data is read will change.

### Tables and fields used 

| **Table/field**        | **Purpose**                                                |
|------------------------|------------------------------------------------------------|
| `u_fin_pra_review` | Stores cases in the banking review queue.                  |
| `u_state` | Choice field; pending is the internal value.               |
| `u_risk_profile` | Reference on the review record pointing to a risk profile. |
| `u_risk_profile` (table) | Stores the related risk-profile records.                   |
| `u_tier` | Risk tier on the profile (string or choice).               |

### Prerequisites for Troubleshooting

- **Use a development or test instance.** Select the FIN-PRA application scope. Check the actual internal names in the table dictionary; scoped table names may differ.

- **Prepare test records.** Use 10, 50, and 100 pending cases with sample references. Some cases can share a profile. Do not use customer banking details.

- **Keep security in place.** Use the existing reviewer access rules and test record visibility separately from the administrator test.

Source: supplied ServiceNow performance-optimization notes (slow transactions and N+1 queries). The banking scenario and field names are examples; no actual FIN-PRA records or incident logs were provided.

## 2. Performance Investigation and Bottleneck Identification

Open the worklist in the test instance and reproduce the performance issue. Navigate to **All → System Logs → Transactions** to identify the transactions related to the affected worklist and compare their response times. Enable **Session Debug → Debug SQL** to monitor database queries and check whether the same risk-profile table is being queried repeatedly. Once the investigation is complete, disable SQL debugging.

### Read-only transaction check

Open **System Definition → Scripts - Background** in the development instance and select the appropriate scope.

```javascript
var tx = new GlideRecord('syslog_transaction');
tx.addQuery('sys_created_on', '>=', gs.minutesAgo(30));
tx.addQuery('url', 'CONTAINS', 'fin_pra_review');
tx.orderByDesc('response_time');
tx.setLimit(20);
tx.query();

while (tx.next()) {
    gs.info('Elapsed: ' + tx.getValue('response_time'));
}
```

![Transaction query editor illustration](assets/01-transaction-query.png)

*Illustrative query editor from the source document; not live transaction evidence.*

Replace the URL filter with your actual request path. The script shows recent slow calls. The SQL trace is what helps identify repeated risk-profile lookups. Do not log sensitive request details.

## 3. Existing Script — Before Performance Optimization

In the development or test instance, open All → System Definition → Script Includes. Create a temporary server-side Script Include named `FINPRAReviewBefore`. Keep Active selected and Client callable unchecked. Use the correct application scope and restrict access to that scope.

```javascript
function FINPRAReviewBefore() {
    var rows = [], lookups = 1;
    var review = new GlideRecordSecure('u_fin_pra_review');
    review.addQuery('u_state', 'pending');
    review.orderBy('sys_created_on');
    review.orderBy('sys_id');
    review.setLimit(100);
    review.query();

    while (review.next()) {
        var id = review.getValue('u_risk_profile');
        var tier = null;
        if (id) {
            // One more lookup for each case.
            var profile = new GlideRecordSecure('u_risk_profile');
            lookups++;
            if (profile.get(id) &&
                profile.getElement('u_tier').canRead()) {
                tier = profile.getValue('u_tier');
            }
        }
        rows.push({sys_id: review.getUniqueValue(),
                   risk_tier: tier});
    }
    gs.info('BEFORE: rows=' + rows.length + ', lookups=' + lookups);
    return rows;
}
```

![Existing script editor reference](assets/02-before-script.png)

*Script editor reference. Save the code above as the named Script Include, not just in a previous background-script session.*

### Existing Script Execution Flow

First, the script reads the pending review cases. Then, inside the while loop, it looks up each case’s risk profile. The lookups counter is only for this test; it counts the calls made by this script.

For 100 cases with a risk profile, the script makes 1 call to get the cases and 100 calls to get their profiles. This is called the N+1 problem. Even if cases share a profile, the same lookup may run multiple times.

The actual number of SQL statements may differ because ServiceNow also runs internal queries and access checks. The test counts only the `query()` and `get()` calls in this code.

## 4. Optimized Script — Performance Improvements

Create a second temporary server-side Script Include named `FINPRAReviewAfter`, using the same settings. This code keeps the worklist filter and result size unchanged. It builds a list of unique risk-profile IDs, then loads all the available profiles together.

```javascript
function FINPRAReviewAfter() {
    var rows = [], ids = [], tierById = {}, lookups = 1;
    var review = new GlideRecordSecure('u_fin_pra_review');
    review.addQuery('u_state', 'pending');
    review.orderBy('sys_created_on');
    review.orderBy('sys_id');
    review.setLimit(100);
    review.query();
    while (review.next()) {
        var id = review.getValue('u_risk_profile');
        rows.push({sys_id: review.getUniqueValue(), ref: id});
        if (id && ids.indexOf(id) === -1) ids.push(id);
    }

    if (ids.length) {
        // One query for all unique profile references.
        var profile = new GlideRecordSecure('u_risk_profile');
        profile.addQuery('sys_id', 'IN', ids.join(','));
        profile.setLimit(ids.length);
        profile.query();
        lookups++;
        while (profile.next()) {
            if (profile.getElement('u_tier').canRead()) {
                tierById[profile.getUniqueValue()] =
                    profile.getValue('u_tier');
            }
        }
    }
    var result = [];
    for (var i = 0; i < rows.length; i++) {
        var tier = tierById[rows[i].ref];
        result.push({sys_id: rows[i].sys_id,
            risk_tier: tier === undefined ? null : tier});
    }
    gs.info('AFTER: rows=' + result.length + ', lookups=' + lookups);
    return result;
}
```

![Optimized script editor reference](assets/03-optimized-script.png)

*Script editor reference for the optimized version.*

### Key Code Changes and Performance Improvements

The database lookup is moved outside the case loop. The script uses one query for cases and one for their profiles. The results are matched in memory. If a profile is missing or cannot be read, the risk tier stays empty (null).

Before using this change in the real application, check that the same reviewer sees the same results and that all permissions and paging rules still work. Do not change the production service just to add these test counters.

## 5. Script Execution and Performance Validation

In **Scripts - Background**, choose the same application scope as the two Script Includes. Run the following code after saving both scripts. The Script Include names must exactly match their function names. Select the application scope in which they were created before running the test. This is a read-only test. Leave the rollback option on; use an approved test environment.

```javascript
var before = FINPRAReviewBefore();
var after = FINPRAReviewAfter();

gs.info('Same data: ' +
    (JSON.stringify(before) === JSON.stringify(after)));
```

![Original comparison example](assets/04-comparison-script.png)

*Original reference screenshot uses generic function names. Use the corrected, copyable code above for the FIN-PRA Script Includes.*

With 100 pending test cases that all have profile references, expect BEFORE: rows=100, lookups=101; AFTER: rows=100, lookups=2; and Same data: true. Both versions should return the same results.

```text
BEFORE: rows=100, lookups=101
AFTER: rows=100, lookups=2
Same data: true
```

![Mock test output](assets/05-test-output.png)

*Local mock JavaScript results reformatted for documentation; not an actual ServiceNow run or measured SQL count.*

| Metric (100 referenced cases) | Before | After |
| --- | ---: | ---: |
| Cases processed | 100 | 100 |
| Script-level lookup calls | 101 | 2 |
| Lookup reduction | — | 98.02% |

This is a reduction in explicit lookup calls, not a measured 98.02% reduction in response time.

### Pre-Deployment Validation and Release

| **Check**                     | **Expected result**                                                      |
|-------------------------------|--------------------------------------------------------------------------|
| 10, 50 and 100 cases          | Same case IDs and risk tiers; no extra per-row lookups.                  |
| Missing or restricted profile | No risk information returned when access is denied.                      |
| Reviewer role and peak load   | Same authorized records, faster worklist if confirmed by actual timings. |

Before deploying the optimized script, take a backup of the existing Script Include. Validate the changes in the development environment and compare the response times before and after optimization. Ensure that the application returns the same records, maintains existing business functionality, and follows the configured access control rules. If any unexpected behavior is identified, revert to the previous version of the script.

**Testing Status:** Initial testing using sample records was completed successfully, including scenarios with missing risk profiles and restricted access. Final performance testing and ACL validation in the ServiceNow development environment are required before production deployment.

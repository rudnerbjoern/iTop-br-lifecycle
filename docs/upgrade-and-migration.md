# Upgrade br-lifecycle to 3.3.0 and migrate integrations

## Before running iTop setup

- Back up the database, configuration and module files together. Record the
  previous **extension** version and verify [provider versions](installation.md).
- Export object IDs and both date columns where available. Record counts of
  empty, equal and conflicting values. Preserve extended and ESU dates separately.
- Pause writers. Search saved queries, mappings and code for both deprecated
  date codes and the three removed OSVersion lists below. Inventory the
  actual account permissions and reconciliation keys.
- Export category IDs, names, scopes, domain links, rule IDs, names, owners,
  flags and queries. Rename custom rules that match the replacement list
  below, for example to `Local - Mainstream review`. Retain the old query
  for comparison. Check any references by name.

## When setup copies dates

[LifeCycleManagementInstaller](../br-lifecycle/module.br-lifecycle.php)
runs `AfterDatabaseCreation`. It checks `$sPreviousVersion`. For an installed
version below 3.3.0 other than the empty string or `0.0.0` it calls
`MigrateEndOfSupport` twice, in this order.

| Migration source | Native target in 3.3.0 | Meaning | Excluded substitutes |
| --- | --- | --- | --- |
| `Model.eosl` | `Model.end_of_support` | Hardware service deadline | `Model.eol` |
| `OSVersion.eomss` | `OSVersion.end_of_support` | OS mainstream deadline | `OSVersion.eol` and `OSVersion.eoesu` |

The class tables resolved by `MetaModel::DBGetTable` must contain the old
and native columns. The installer reads candidate IDs and performs a
conditional update per ID, checking source and target again. It treats
NULL, an empty string and `0000-00-00` as empty. A NULL source fails the
candidate predicate. No format repair or chronological correction occurs.

```mermaid
flowchart TD
    A["AfterDatabaseCreation"] --> B{"Installed pre-3.3.0 version?"}
    B -->|Yes| C["Model then OSVersion"]
    C --> D{"Legacy date present?"}
    D -->|No| G["Next record"]
    D -->|Yes| E{"Native date empty?"}
    E -->|Yes| F["Copy legacy value"]
    E -->|No| H["Keep native and log both"]
    F --> G
    H --> G
    G -->|More| D
    G -->|Done| I["Evaluate audit version gates"]
    B -->|No| I
```

## Migration decisions for both classes

| Legacy | Native | Outcome | Setup log for this date |
| --- | --- | --- | --- |
| Present | Empty | Copy source to target, retain source | No skip entry |
| Empty | Present | Preserve target | None |
| Empty | Empty | Leave unknown | None |
| Present | Equal | Keep both unchanged | Skip with both values |
| Present | Different | Native wins, retain source | Skip with both values |
| Re-run with the old version again | Now occupied | Preserve target, re-evaluate empty targets | Occupied pairs can log again |
| Re-run with previous version 3.3.0 | Any | Skip migration | None |
| Later legacy edit | Any | No ongoing synchronization | No migration on edit |

After a zero-row update the installer rereads the pair. It reports a
still-populated source and occupied target through `SetupLog::Info` with
class, ID and both dates. If the pair no longer qualifies there is no
skip message. The two deprecated attributes remain stored, outside the
supplied forms. Do not rely on their continued availability.

## Which audit queries can setup overwrite?

If `AuditRule` exists and the previous version is below 3.3.0,
`InstallPhysicalDeviceAuditRules` and `InstallOSVersionAuditRules` call
`InstallAuditCategoryRules`. The OS loop skips unavailable device classes.
The helper fetches a category by name, then enumerates rules by its ID.
It compares rule names as exact PHP array keys.

| Previous module version | Copy dates | Create missing physical category or rules | Create missing OS categories or rules | Update matching queries | Domain/link pass |
| --- | --- | --- | --- | --- | --- |
| Fresh, empty string or 0.0.0 | No | Yes | Yes | Yes if present | Yes |
| Installed below 0.2.0, excluding fresh markers | Yes | Yes | Yes | Yes | Yes |
| 0.2.0 to below 3.2.0 | Yes | No | Yes | Yes | Yes |
| 3.2.0 to below 3.3.0 | Yes | No | No | Yes | No |
| 3.3.0 or later | No | No | No | No | No |

- In **Physical Device Lifecycle**, `00 - Outdated` and the four EoSL
  names qualify. In **Server OS Version Lifecycle**, **Virtual Machine OS
  Version Lifecycle** and **PC OS Version Lifecycle**, the combined rule
  and four EoMSS names qualify. See the [exact names and OQL](audit-rules.md).
- For each matching rule with different text, even a local customization,
  setup sets only `query`, writes the object and logs its ID. ID, owner,
  description, flag and other settings survive. Equal text causes no write.
  Existing category scopes are preserved. Other categories, renamed rules
  and existing standalone EoL and EoESU rules retain their queries.
- Missing categories and rules remain absent outside their creation gates.
  Inside a gate a renamed custom rule may coexist with a new standard rule
  under its original name. Adding an optional module later does not by
  itself recreate audits on a 3.3.0 rerun.
- Independently below 3.2.0, if `AuditDomain` exists, setup looks up or
  creates **Lifecycle Management**, looks up the four named categories
  and attempts a `lnkAuditCategoryToAuditDomain` write for each positive
  ID pair. There is no existing-link lookup. Replaying this gate can
  attempt duplicate links. Check the log and links after a retry.
- Category and rule creation exceptions are logged. A failed category
  creation stops work for that category. The query update path has no
  equivalent local catch. Verify the resulting objects after setup.

## Migration examples for external consumers

Apply the following replacements only in the indicated class context.
Keep the same object IDs, filters, permissions and field meaning.

| Consumer | Legacy example | 3.3.0 example | Verify |
| --- | --- | --- | --- |
| Saved OQL | `SELECT Model WHERE eosl < NOW()` | `SELECT Model WHERE end_of_support < NOW()` | Compare IDs against native winners |
| Dashboard | `SELECT OSVersion WHERE ISNULL(eomss)` | `SELECT OSVersion WHERE ISNULL(end_of_support)` | Refresh the widget and check its population |
| Custom audit | `m.eosl < NOW()` | `m.end_of_support < NOW()` | Keep the Model join, category and flag |
| CSV import | Model header `id,eosl,eol` | `id,end_of_support,eol` | Map codes and reconcile by ID |
| CSV export | OSVersion `id,eomss,eol,eoesu` | `id,end_of_support,eol,eoesu` | Update downstream column bindings |
| REST client | Model `"fields":{"eosl":"2029-06-30"}` | `"fields":{"end_of_support":"2029-06-30"}` | Read back the same ID and update output fields |
| Data collector | `mainstream_until → OSVersion.eomss` | `mainstream_until → OSVersion.end_of_support` | Inspect a staged record with missing mainstream |
| Data synchronization | `service_until → Model.eosl` | `service_until → Model.end_of_support` | Check attribute ownership and null handling |
| Custom extension | `$version->Get('eomss')` | `$version->Get('end_of_support')` | Review XML targets and PHP writes too |
| Reporting tool | `Model.eosl`, `OSVersion.eomss` | `Model.end_of_support`, `OSVersion.end_of_support` | Retain separate hardware and OS aliases |

REST cells are payload fragments. For example, request these fields on
the existing OSVersion read operation after migrating the mapping.

```json
{
    "operation": "core/get",
    "class": "OSVersion",
    "key": 41,
    "output_fields": "name,end_of_support,eol,eoesu"
}
```

## Replace legacy OSVersion device collections

Both `itop/2.7` and `itop/3.2` define three linked sets on OSVersion.
In 3.3.0 **Devices using this OS version** is a UI tab. It does not expose
a replacement attribute or preserve the old names for an API client.
Remove these fields from output lists and retrieve devices by their keys.

| Legacy collection | Query for OSVersion ID 41 | Provider |
| --- | --- | --- |
| `OSVersion.server_list` | `SELECT Server WHERE osversion_id = 41` | itop-config-mgmt |
| `OSVersion.virtualmachine_list` | `SELECT VirtualMachine WHERE osversion_id = 41` | itop-virtualization-mgmt |
| `OSVersion.pc_list` | `SELECT PC WHERE osversion_id = 41` | itop-endusers-devices |

Substitute the saved version ID, skip unavailable or unreadable classes
and reconcile returned IDs per class. Keep the existing device assignments.
To reproduce the combined list, see the [tab query](device-relationships.md).

## After setup

1. Compare both tables by ID with the backup and review every logged
   conflict. Confirm that empty mainstream dates stayed empty even where
   extended support or security update dates exist.
2. Compare audit IDs, owners, flags, scopes, links and queries with the
   export. Verify renamed rules, check missing categories against the gates
   and run the [boundary cases](date-windows.md) on test data.
3. Test one import, read-back and export per class in a safe environment.
   Check the linked device fields and dashboard counts. Resume writers
   only after they target the native fields. Monitor the next synchronization
   for unexpected blanks or legacy writes.

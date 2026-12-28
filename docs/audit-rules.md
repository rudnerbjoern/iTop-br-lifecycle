# Lifecycle audit rules in br-lifecycle 3.3.0

## Read the audit matrix

The [installer](../br-lifecycle/module.br-lifecycle.php) supplies up to 48
rules in four categories under **Lifecycle Management**. The heading of
each table is the exact category name. Its OQL block is the category's
`definition_set`. For every row, append a newline, `AND`, one space and the literal
condition to that block to obtain the complete installed rule query.
Each result pairs a production device with the indicated reference record.
New rules set `valid_flag` to `false`, so matching rows inside the category
are findings. Check the actual category scope and flag on customized audits.

Every row is created if missing on a fresh install with `AuditRule` and
the indicated class available. **Update** means setup replaces differing
OQL under that exact name in that category when upgrading from below 3.3.0.
**Keep** leaves existing OQL alone. The creation thresholds below refer to
the previous extension version. See [setup behavior](upgrade-and-migration.md)
for absent categories, links and repeated runs.

```mermaid
flowchart TD
    A["Device"] --> B{"Production and linked?"}
    B -->|No| C["Outside base query"]
    B -->|Yes| D["Join Model or OSVersion"]
    D --> E{"Any date before NOW()?"}
    E -->|Yes| F["00 - Outdated"]
    E -->|No| G["No combined match"]
    D --> H["Evaluate each date against four independent windows"]
```

## Why does 00 - Outdated flag a supported server?

The two shared filters and the parenthesized milestone group are joined by
`AND`. Within the group **one** true comparison is enough. Here is the full
Server OS rule.

```oql
SELECT s,osv FROM Server AS s JOIN OSVersion AS osv ON s.osversion_id = osv.id
WHERE s.status='production' AND s.osversion_id != 0
AND (osv.end_of_support < NOW() OR osv.eol < NOW() OR osv.eoesu < NOW())
```

Past mainstream and future extended support therefore produce a finding.
An unknown milestone cannot cause a positive comparison. Another known
past date still suffices. Two past dates yield one combined match for the
device and can also trigger two individual outdated rules. A server may
appear separately in hardware audits. Investigate entitlement, actual
patching and business impact before assigning risk. No rule establishes
a vulnerability or tests whether a device has a support contract.

## Physical Device Lifecycle

Target `PhysicalDevice` requires `itop-config-mgmt`.
EoSL checks model support and EoL checks model life.
Create missing entries only below 0.2.0.

```oql
SELECT pd,m FROM PhysicalDevice AS pd JOIN Model AS m ON pd.model_id = m.id
WHERE pd.status='production' AND pd.model_id != 0
```

| Exact rule name | Matching deadline | OQL condition appended with `AND` | Upgrade |
| --- | --- | --- | --- |
| 00 - Outdated | Any past milestone | `(m.eol < NOW() OR m.end_of_support < NOW())` | Update |
| 01 - EoSL outdated | Past | `m.end_of_support < NOW()` | Update |
| 02 - EoSL in 30 days | Next 30 days | `m.end_of_support > NOW() AND m.end_of_support < DATE_ADD(NOW(), INTERVAL 30 DAY)` | Update |
| 03 - EoSL this year | Current year | `m.end_of_support > DATE_FORMAT(NOW(),'%Y-01-01 00:00:00') AND m.end_of_support < DATE_FORMAT(NOW(),'%Y-12-31 23:59:59')` | Update |
| 04 - EoSL next year | Following year | `m.end_of_support > DATE_FORMAT(DATE_ADD(NOW(), INTERVAL 1 YEAR),'%Y-01-01 00:00:00') AND m.end_of_support < DATE_FORMAT(DATE_ADD(NOW(), INTERVAL 1 YEAR),'%Y-12-31 23:59:59')` | Update |
| 01 - EoL outdated | Past | `m.eol < NOW()` | Keep |
| 02 - EoL in 30 days | Next 30 days | `m.eol > NOW() AND m.eol < DATE_ADD(NOW(), INTERVAL 30 DAY)` | Keep |
| 03 - EoL this year | Current year | `m.eol > DATE_FORMAT(NOW(),'%Y-01-01 00:00:00') AND m.eol < DATE_FORMAT(NOW(),'%Y-12-31 23:59:59')` | Keep |
| 04 - EoL next year | Following year | `m.eol > DATE_FORMAT(DATE_ADD(NOW(), INTERVAL 1 YEAR),'%Y-01-01 00:00:00') AND m.eol < DATE_FORMAT(DATE_ADD(NOW(), INTERVAL 1 YEAR),'%Y-12-31 23:59:59')` | Keep |

## Server OS Version Lifecycle

Target `Server` requires `itop-config-mgmt`.
EoMSS checks mainstream, EoL extended and EoESU security update deadlines.
Create missing entries only below 3.2.0.

```oql
SELECT s,osv FROM Server AS s JOIN OSVersion AS osv ON s.osversion_id = osv.id
WHERE s.status='production' AND s.osversion_id != 0
```

| Exact rule name | Matching deadline | OQL condition appended with `AND` | Upgrade |
| --- | --- | --- | --- |
| 00 - Outdated | Any past milestone | `(osv.end_of_support < NOW() OR osv.eol < NOW() OR osv.eoesu < NOW())` | Update |
| 01 - EoMSS outdated | Past | `osv.end_of_support < NOW()` | Update |
| 02 - EoMSS in 30 days | Next 30 days | `osv.end_of_support > NOW() AND osv.end_of_support < DATE_ADD(NOW(), INTERVAL 30 DAY)` | Update |
| 03 - EoMSS this year | Current year | `osv.end_of_support > DATE_FORMAT(NOW(),'%Y-01-01 00:00:00') AND osv.end_of_support < DATE_FORMAT(NOW(),'%Y-12-31 23:59:59')` | Update |
| 04 - EoMSS next year | Following year | `osv.end_of_support > DATE_FORMAT(DATE_ADD(NOW(), INTERVAL 1 YEAR),'%Y-01-01 00:00:00') AND osv.end_of_support < DATE_FORMAT(DATE_ADD(NOW(), INTERVAL 1 YEAR),'%Y-12-31 23:59:59')` | Update |
| 01 - EoL outdated | Past | `osv.eol < NOW()` | Keep |
| 02 - EoL in 30 days | Next 30 days | `osv.eol > NOW() AND osv.eol < DATE_ADD(NOW(), INTERVAL 30 DAY)` | Keep |
| 03 - EoL this year | Current year | `osv.eol > DATE_FORMAT(NOW(),'%Y-01-01 00:00:00') AND osv.eol < DATE_FORMAT(NOW(),'%Y-12-31 23:59:59')` | Keep |
| 04 - EoL next year | Following year | `osv.eol > DATE_FORMAT(DATE_ADD(NOW(), INTERVAL 1 YEAR),'%Y-01-01 00:00:00') AND osv.eol < DATE_FORMAT(DATE_ADD(NOW(), INTERVAL 1 YEAR),'%Y-12-31 23:59:59')` | Keep |
| 01 - EoESU outdated | Past | `osv.eoesu < NOW()` | Keep |
| 02 - EoESU in 30 days | Next 30 days | `osv.eoesu > NOW() AND osv.eoesu < DATE_ADD(NOW(), INTERVAL 30 DAY)` | Keep |
| 03 - EoESU this year | Current year | `osv.eoesu > DATE_FORMAT(NOW(),'%Y-01-01 00:00:00') AND osv.eoesu < DATE_FORMAT(NOW(),'%Y-12-31 23:59:59')` | Keep |
| 04 - EoESU next year | Following year | `osv.eoesu > DATE_FORMAT(DATE_ADD(NOW(), INTERVAL 1 YEAR),'%Y-01-01 00:00:00') AND osv.eoesu < DATE_FORMAT(DATE_ADD(NOW(), INTERVAL 1 YEAR),'%Y-12-31 23:59:59')` | Keep |

## Virtual Machine OS Version Lifecycle

Target `VirtualMachine` requires `itop-virtualization-mgmt`.
EoMSS checks mainstream, EoL extended and EoESU security update deadlines.
Create missing entries only below 3.2.0.

```oql
SELECT vm,osv FROM VirtualMachine AS vm JOIN OSVersion AS osv ON vm.osversion_id = osv.id
WHERE vm.status='production' AND vm.osversion_id != 0
```

| Exact rule name | Matching deadline | OQL condition appended with `AND` | Upgrade |
| --- | --- | --- | --- |
| 00 - Outdated | Any past milestone | `(osv.end_of_support < NOW() OR osv.eol < NOW() OR osv.eoesu < NOW())` | Update |
| 01 - EoMSS outdated | Past | `osv.end_of_support < NOW()` | Update |
| 02 - EoMSS in 30 days | Next 30 days | `osv.end_of_support > NOW() AND osv.end_of_support < DATE_ADD(NOW(), INTERVAL 30 DAY)` | Update |
| 03 - EoMSS this year | Current year | `osv.end_of_support > DATE_FORMAT(NOW(),'%Y-01-01 00:00:00') AND osv.end_of_support < DATE_FORMAT(NOW(),'%Y-12-31 23:59:59')` | Update |
| 04 - EoMSS next year | Following year | `osv.end_of_support > DATE_FORMAT(DATE_ADD(NOW(), INTERVAL 1 YEAR),'%Y-01-01 00:00:00') AND osv.end_of_support < DATE_FORMAT(DATE_ADD(NOW(), INTERVAL 1 YEAR),'%Y-12-31 23:59:59')` | Update |
| 01 - EoL outdated | Past | `osv.eol < NOW()` | Keep |
| 02 - EoL in 30 days | Next 30 days | `osv.eol > NOW() AND osv.eol < DATE_ADD(NOW(), INTERVAL 30 DAY)` | Keep |
| 03 - EoL this year | Current year | `osv.eol > DATE_FORMAT(NOW(),'%Y-01-01 00:00:00') AND osv.eol < DATE_FORMAT(NOW(),'%Y-12-31 23:59:59')` | Keep |
| 04 - EoL next year | Following year | `osv.eol > DATE_FORMAT(DATE_ADD(NOW(), INTERVAL 1 YEAR),'%Y-01-01 00:00:00') AND osv.eol < DATE_FORMAT(DATE_ADD(NOW(), INTERVAL 1 YEAR),'%Y-12-31 23:59:59')` | Keep |
| 01 - EoESU outdated | Past | `osv.eoesu < NOW()` | Keep |
| 02 - EoESU in 30 days | Next 30 days | `osv.eoesu > NOW() AND osv.eoesu < DATE_ADD(NOW(), INTERVAL 30 DAY)` | Keep |
| 03 - EoESU this year | Current year | `osv.eoesu > DATE_FORMAT(NOW(),'%Y-01-01 00:00:00') AND osv.eoesu < DATE_FORMAT(NOW(),'%Y-12-31 23:59:59')` | Keep |
| 04 - EoESU next year | Following year | `osv.eoesu > DATE_FORMAT(DATE_ADD(NOW(), INTERVAL 1 YEAR),'%Y-01-01 00:00:00') AND osv.eoesu < DATE_FORMAT(DATE_ADD(NOW(), INTERVAL 1 YEAR),'%Y-12-31 23:59:59')` | Keep |

## PC OS Version Lifecycle

Target `PC` requires `itop-endusers-devices`.
EoMSS checks mainstream, EoL extended and EoESU security update deadlines.
Create missing entries only below 3.2.0.

```oql
SELECT pc,osv FROM PC AS pc JOIN OSVersion AS osv ON pc.osversion_id = osv.id
WHERE pc.status='production' AND pc.osversion_id != 0
```

| Exact rule name | Matching deadline | OQL condition appended with `AND` | Upgrade |
| --- | --- | --- | --- |
| 00 - Outdated | Any past milestone | `(osv.end_of_support < NOW() OR osv.eol < NOW() OR osv.eoesu < NOW())` | Update |
| 01 - EoMSS outdated | Past | `osv.end_of_support < NOW()` | Update |
| 02 - EoMSS in 30 days | Next 30 days | `osv.end_of_support > NOW() AND osv.end_of_support < DATE_ADD(NOW(), INTERVAL 30 DAY)` | Update |
| 03 - EoMSS this year | Current year | `osv.end_of_support > DATE_FORMAT(NOW(),'%Y-01-01 00:00:00') AND osv.end_of_support < DATE_FORMAT(NOW(),'%Y-12-31 23:59:59')` | Update |
| 04 - EoMSS next year | Following year | `osv.end_of_support > DATE_FORMAT(DATE_ADD(NOW(), INTERVAL 1 YEAR),'%Y-01-01 00:00:00') AND osv.end_of_support < DATE_FORMAT(DATE_ADD(NOW(), INTERVAL 1 YEAR),'%Y-12-31 23:59:59')` | Update |
| 01 - EoL outdated | Past | `osv.eol < NOW()` | Keep |
| 02 - EoL in 30 days | Next 30 days | `osv.eol > NOW() AND osv.eol < DATE_ADD(NOW(), INTERVAL 30 DAY)` | Keep |
| 03 - EoL this year | Current year | `osv.eol > DATE_FORMAT(NOW(),'%Y-01-01 00:00:00') AND osv.eol < DATE_FORMAT(NOW(),'%Y-12-31 23:59:59')` | Keep |
| 04 - EoL next year | Following year | `osv.eol > DATE_FORMAT(DATE_ADD(NOW(), INTERVAL 1 YEAR),'%Y-01-01 00:00:00') AND osv.eol < DATE_FORMAT(DATE_ADD(NOW(), INTERVAL 1 YEAR),'%Y-12-31 23:59:59')` | Keep |
| 01 - EoESU outdated | Past | `osv.eoesu < NOW()` | Keep |
| 02 - EoESU in 30 days | Next 30 days | `osv.eoesu > NOW() AND osv.eoesu < DATE_ADD(NOW(), INTERVAL 30 DAY)` | Keep |
| 03 - EoESU this year | Current year | `osv.eoesu > DATE_FORMAT(NOW(),'%Y-01-01 00:00:00') AND osv.eoesu < DATE_FORMAT(NOW(),'%Y-12-31 23:59:59')` | Keep |
| 04 - EoESU next year | Following year | `osv.eoesu > DATE_FORMAT(DATE_ADD(NOW(), INTERVAL 1 YEAR),'%Y-01-01 00:00:00') AND osv.eoesu < DATE_FORMAT(DATE_ADD(NOW(), INTERVAL 1 YEAR),'%Y-12-31 23:59:59')` | Keep |

See [date windows](date-windows.md) for midnight, January 1 and overlaps.
The [OQL cookbook](oql-examples.md) gives separate reporting queries.

# Plan hardware refreshes and OS upgrades with iTop 3.3

## Build a fictional inventory

Use 2028-02-01 at noon as the reporting instant. All names, keys and dates
are fictional. The example uses the base module plus end-user devices and
virtualization. Reuse your actual IDs when running the [cookbook](oql-examples.md).
Its relative dates move with the database clock. To reproduce the sample
counts, replace `CURRENT_DATE()` in the metric queries with `'2028-02-01'`
and restrict the results to the six example devices. For example, this
fixed version of Q21 should return north-pc in the sample inventory.

```oql
SELECT PhysicalDevice AS d WHERE d.status = 'production'
AND d.model_end_of_support > '2028-02-01'
AND d.model_end_of_support <= DATE_ADD('2028-02-01', INTERVAL 30 DAY)
```

| Model ID and name | Type | End of support | EoL |
| --- | --- | --- | --- |
| 12 Atlas S | Server | 2028-01-15 | 2028-06-30 |
| 13 Atlas P | PC | 2028-02-20 | 2029-03-31 |
| 14 Jet N | NetworkDevice | Unknown | 2028-02-29 |

| OSVersion ID and name | Mainstream | Extended | ESU |
| --- | --- | --- | --- |
| 41 Nimbus 4 | 2027-12-31 | 2028-12-31 | 2029-06-30 |
| 42 Nimbus 5 | 2029-12-31 | 2030-12-31 | Unknown |

Create the three models under their matching brands and device types.
Use one OS family for both Nimbus releases. Enter the dates on these five
records and leave unknown values empty. Assign the following devices,
all in production. A dash means the relationship does not apply.

| Organization | Device | Class | Model ID | OSVersion ID |
| --- | --- | --- | --- | --- |
| North (7) | north-db | Server | 12 | 41 |
| South (8) | south-api | Server | 12 | 42 |
| North (7) | north-pc | PC | 13 | 41 |
| South (8) | south-vm | VirtualMachine | — | 41 |
| North (7) | north-edge | NetworkDevice | 14 | — |
| South (8) | south-pc | PC | Unassigned | Unassigned |

## Turn findings into work

1. **Hardware refresh.** Open Atlas S → **Physical devices** or run Q36.
   Both servers share expired hardware support. Check service agreements
   and capacity with both owners. Budget two replacements before June 30,
   with separate maintenance windows. A corrected Atlas S support date
   changes both projections.
2. **OS upgrade.** Open Nimbus 4 → **Devices using this OS version**.
   Confirm north-db, north-pc and south-vm. Compare Q17–Q19. Mainstream
   has passed even though extended support continues. Obtain evidence
   of purchased coverage or schedule compatible upgrades. After an actual
   upgrade, change the device assignment to Nimbus 5 and verify its tab
   and dates. Changing the shared Nimbus 4 dates would affect all three.
3. **Upcoming deadlines.** Q21 returns north-pc for support. Q09 returns
   north-edge for life. Schedule each review with the owning organization.
   Q22 and Q23 widen the planning period to 90 or 180 days.
4. **Data quality.** Q07 and Q34 find south-pc. Check its inventory and
   fill the links first. Q26 finds north-edge. Ask for the model support
   date. Q35 flags south-api for unknown ESU. Record whether the program
   applies before treating that blank as a data defect.
5. **Migration rehearsal.** In an older test copy, export Atlas S and
   Nimbus 4 by ID, record native values where available, then follow the
   [migration matrix](upgrade-and-migration.md). Reconcile both native
   dates and compare the affected device IDs after setup.

## Reporting metrics and example results

These are proposed measures. The module supplies dates and audit queries.
Configure the reports, counts, owner review and dashboards in your own tools.
Use the named [OQL examples](oql-examples.md) with one consistent account,
organization scope and cutoff. Count distinct (class, ID) pairs, including
a device only once per measure. Every row below uses `status = 'production'`.
**Physical** means PhysicalDevice subclasses. **OS** means Server, PC and VM.

| Measure and scope | Numerator | Denominator | Required fields besides status and ID | Example OQL | Sample result and limitation |
| --- | --- | --- | --- | --- | --- |
| Complete hardware lifecycle data, physical | Model linked and both dates present | All production physical devices | `model_id`, `model_end_of_support`, `model_eol` | Q32 divided by Q31 × 100 | 3/5 = 60%. Report N/A on zero denominator. OS dates excluded. |
| Expired hardware support, physical | Model support before today | — | `model_id`, `model_end_of_support` | Q06 | 2. Unknown dates excluded. |
| Expired OS mainstream, OS | Mainstream before today | — | `os_end_of_support` | Q33 | 3. Extended coverage may apply. |
| Approaching hardware support expiry, physical | Support on days 1–30 | — | `model_end_of_support` | Q21 | 1. Excludes today and EoL. |
| Missing model, physical | Unset model key | — | `model_id` | Q07 | 1. Excludes VMs by design. |
| Missing OS version, OS | Unset version key | — | `osversion_id` | Q34 | 1. Remove unavailable classes consistently. |

## Create a local audit and dashboard

Create a separate category for production physical inventory using Q31
as its definition set. Add a rule named **Local - Missing model** with
the following query. Set the validity flag to false to report matches as
exceptions. Test with the unassigned PC and a linked server. The delivered
physical category already filters out devices with no model.

```oql
SELECT PhysicalDevice AS d WHERE d.status = 'production' AND d.model_id = 0
```

Save the Q06, Q21, Q33 and Q34 queries. In a dashboard editor add a count
and a drill-down list for each population. Label hardware and OS separately,
show the reporting date and test the dashboard under the intended reader's
rights. Export device IDs with organization, source ID and milestone for
the monthly review. Compare consecutive snapshots to track deferred
upgrades. Attach cost estimates, criticality and contract evidence outside
the date calculation. Report unknowns separately from confirmed exposures.
A deadline alone proves neither regulatory compliance nor a security gap.

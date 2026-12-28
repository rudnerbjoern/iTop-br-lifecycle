# iTop 3.3 OQL cookbook for br-lifecycle

These are additional reports, separate from the [installed rules](audit-rules.md).
Each example assumes br-lifecycle 3.3.0 and read access to the named classes.
**Base** requires only the mandatory CMDB provider. Other entries name the
additional modules for the complete query. All provider minimums are 3.3.0.

**Validation scope** — Static syntax and model review only. Run each query
in iTop's query tool with the intended user before publishing results.
See the [iTop OQL reference](https://www.itophub.io/wiki/page?id=3_3_0:oql:oql_syntax).
OQL selects objects. Count distinct device keys in the reporting layer.

`CURRENT_DATE()` uses calendar days. Here “expired” excludes today and
“within N days” covers tomorrow through day N. This differs from the
[installer's strict time comparisons](date-windows.md). A NULL date
cannot satisfy a positive date comparison. `ISNULL` tests dates and `= 0`
tests unset keys. `ISNULL` detects SQL NULL only. If an older database
still contains `0000-00-00`, review those values separately. They can
compare as past dates even though the [migration](upgrade-and-migration.md)
treats them as empty. Device projections use `model_id` or `osversion_id`.
Unless specified, queries allow all statuses.

## Hardware lifecycle

### Q01 Which hardware models exist?

Base. Return every visible Model, even with no devices. No time filter.

```oql
SELECT Model
```

### Q02 Which models lack both dates?

Base. Return Model records with neither service nor life information, regardless of time.

```oql
SELECT Model AS m WHERE ISNULL(m.end_of_support) AND ISNULL(m.eol)
```

### Q03 Which models have expired support?

Base. Return models whose own support date is before today.

```oql
SELECT Model AS m WHERE m.end_of_support < CURRENT_DATE()
```

### Q04 Which models approach support expiry?

Base. Return models with support ending on days 1 through 30.

```oql
SELECT Model AS m WHERE m.end_of_support > CURRENT_DATE() AND m.end_of_support <= DATE_ADD(CURRENT_DATE(), INTERVAL 30 DAY)
```

### Q05 Which models reach EoL this year?

Base. Return models by their life date over the whole current calendar year, including January 1.

```oql
SELECT Model AS m WHERE m.eol >= DATE_FORMAT(NOW(),'%Y-01-01') AND m.eol < DATE_FORMAT(DATE_ADD(NOW(), INTERVAL 1 YEAR),'%Y-01-01')
```

### Q06 Which production devices use models past support?

Base. Return physical CIs with a model link and a support date before today. The external field reads Model.

```oql
SELECT PhysicalDevice AS d WHERE d.status = 'production' AND d.model_id != 0 AND d.model_end_of_support < CURRENT_DATE()
```

### Q07 Which production devices lack a model?

Base. Return production physical CIs with an unset model key. No date test.

```oql
SELECT PhysicalDevice AS d WHERE d.status = 'production' AND d.model_id = 0
```

### Q08 Which servers have expired hardware support?

Base. Return servers of any status with a model support date before today via the inherited field.

```oql
SELECT Server AS s WHERE s.model_end_of_support < CURRENT_DATE()
```

### Q09 Which network devices approach hardware EoL?

Base. Return network devices whose model life ends in the next 30 calendar days. IOS support is independent.

```oql
SELECT NetworkDevice AS d WHERE d.model_eol > CURRENT_DATE() AND d.model_eol <= DATE_ADD(CURRENT_DATE(), INTERVAL 30 DAY)
```

### Q10 Which storage systems have expired support?

Requires itop-storage-mgmt. Return arrays linked to a model whose support ended before today.

```oql
SELECT StorageSystem AS d WHERE d.model_end_of_support < CURRENT_DATE()
```

## Operating system lifecycle

### Q11 Which OS versions exist?

Base. List all visible version records including unassigned versions. No time filter.

```oql
SELECT OSVersion
```

### Q12 Which OS versions have no dates?

Base. Return versions with all three dates blank, independent of assignments and time.

```oql
SELECT OSVersion AS v WHERE ISNULL(v.end_of_support) AND ISNULL(v.eol) AND ISNULL(v.eoesu)
```

### Q13 Which versions are past mainstream support?

Base. Return OSVersion records whose mainstream support date precedes today. This tests one milestone only.

```oql
SELECT OSVersion AS v WHERE v.end_of_support < CURRENT_DATE()
```

### Q14 Which versions are past extended support?

Base. Return OSVersion records whose extended support date precedes today. This tests one milestone only.

```oql
SELECT OSVersion AS v WHERE v.eol < CURRENT_DATE()
```

### Q15 Which versions are past extended security updates?

Base. Return OSVersion records whose extended security updates date precedes today. This tests one milestone only.

```oql
SELECT OSVersion AS v WHERE v.eoesu < CURRENT_DATE()
```

### Q16 Which OS versions approach mainstream expiry?

Base. Return versions by their own mainstream date on days 1 through 30.

```oql
SELECT OSVersion AS v WHERE v.end_of_support > CURRENT_DATE() AND v.end_of_support <= DATE_ADD(CURRENT_DATE(), INTERVAL 30 DAY)
```

### Q17 Which Server records use version 41?

Base. Return devices linked by the exact OSVersion key, with no status or date filter. Replace 41 with the saved ID.

```oql
SELECT Server AS d WHERE d.osversion_id = 41
```

### Q18 Which PC records use version 41?

Requires itop-endusers-devices. Return devices linked by the exact OSVersion key, with no status or date filter. Replace 41 with the saved ID.

```oql
SELECT PC AS d WHERE d.osversion_id = 41
```

### Q19 Which VirtualMachine records use version 41?

Requires itop-virtualization-mgmt. Return devices linked by the exact OSVersion key, with no status or date filter. Replace 41 with the saved ID.

```oql
SELECT VirtualMachine AS d WHERE d.osversion_id = 41
```

### Q20 Which production devices run an OS past any milestone?

Requires itop-endusers-devices and itop-virtualization-mgmt. Return devices with at least one linked OS date before today. Remove unavailable class branches and adjacent UNION operators. UNION combines the three selections. For example, without virtualization, remove the line beginning `UNION SELECT VirtualMachine`.

```oql
SELECT Server AS d WHERE d.status = 'production' AND d.osversion_id != 0 AND (d.os_end_of_support < CURRENT_DATE() OR d.os_eol < CURRENT_DATE() OR d.os_eoesu < CURRENT_DATE())
UNION SELECT PC AS d WHERE d.status = 'production' AND d.osversion_id != 0 AND (d.os_end_of_support < CURRENT_DATE() OR d.os_eol < CURRENT_DATE() OR d.os_eoesu < CURRENT_DATE())
UNION SELECT VirtualMachine AS d WHERE d.status = 'production' AND d.osversion_id != 0 AND (d.os_end_of_support < CURRENT_DATE() OR d.os_eol < CURRENT_DATE() OR d.os_eoesu < CURRENT_DATE())
```

## Reporting and data quality

### Q21 Which production devices reach hardware support expiry within 30 days?

Base. Return physical devices via the model support field from tomorrow through day 30, inclusive.

```oql
SELECT PhysicalDevice AS d WHERE d.status = 'production' AND d.model_end_of_support > CURRENT_DATE() AND d.model_end_of_support <= DATE_ADD(CURRENT_DATE(), INTERVAL 30 DAY)
```

### Q22 Which production devices reach hardware support expiry within 90 days?

Base. Return physical devices via the model support field from tomorrow through day 90, inclusive.

```oql
SELECT PhysicalDevice AS d WHERE d.status = 'production' AND d.model_end_of_support > CURRENT_DATE() AND d.model_end_of_support <= DATE_ADD(CURRENT_DATE(), INTERVAL 90 DAY)
```

### Q23 Which production devices reach hardware support expiry within 180 days?

Base. Return physical devices via the model support field from tomorrow through day 180, inclusive.

```oql
SELECT PhysicalDevice AS d WHERE d.status = 'production' AND d.model_end_of_support > CURRENT_DATE() AND d.model_end_of_support <= DATE_ADD(CURRENT_DATE(), INTERVAL 180 DAY)
```

### Q24 Which OS versions reach mainstream expiry this year?

Base. Return OS versions with a mainstream date in the current calendar year. Include January 1 and exclude the first day of the subsequent year.

```oql
SELECT OSVersion AS v WHERE v.end_of_support >= DATE_FORMAT(NOW(),'%Y-01-01') AND v.end_of_support < DATE_FORMAT(DATE_ADD(NOW(), INTERVAL 1 YEAR),'%Y-01-01')
```

### Q25 Which OS versions reach mainstream expiry next year?

Base. Return OS versions with a mainstream date in the following calendar year. Include January 1 and exclude the first day of the subsequent year.

```oql
SELECT OSVersion AS v WHERE v.end_of_support >= DATE_FORMAT(DATE_ADD(NOW(), INTERVAL 1 YEAR),'%Y-01-01') AND v.end_of_support < DATE_FORMAT(DATE_ADD(NOW(), INTERVAL 2 YEAR),'%Y-01-01')
```

### Q26 Which devices have incomplete hardware dates?

Base. Return production physical CIs with a model but at least one missing model date. Use Q07 separately for missing links. No time filter.

```oql
SELECT PhysicalDevice AS d WHERE d.status = 'production' AND d.model_id != 0 AND (ISNULL(d.model_end_of_support) OR ISNULL(d.model_eol))
```

### Q27 Which models need a chronology review?

Base. Return models with life ending before service. No reference clock. Check local policy because this sequence can be intentional.

```oql
SELECT Model AS m WHERE m.eol < m.end_of_support
```

### Q28 Which OS dates appear out of order?

Base. Return versions with any inverted pair, including a security date before mainstream when the middle date is absent. No time window.

```oql
SELECT OSVersion AS v WHERE v.eol < v.end_of_support OR v.eoesu < v.eol OR v.eoesu < v.end_of_support
```

### Q29 Which production devices in organization 7 are past hardware support?

Base. Replace 7 with the Organization ID. Return physical CIs owned by that organization with model support before today.

```oql
SELECT PhysicalDevice AS d WHERE d.status = 'production' AND d.org_id = 7 AND d.model_end_of_support < CURRENT_DATE()
```

### Q30 Which servers are past hardware or OS support?

Base. Return production servers with either model service or OS mainstream before today. External fields let one known date qualify even if the other link is absent.

```oql
SELECT Server AS s WHERE s.status = 'production' AND (s.model_end_of_support < CURRENT_DATE() OR s.os_end_of_support < CURRENT_DATE())
```

### Q31 Which devices form the production hardware denominator?

Base. Return all visible production physical CIs, including missing model links, without a date condition.

```oql
SELECT PhysicalDevice AS d WHERE d.status = 'production'
```

### Q32 Which production devices have complete hardware dates?

Base. Return production physical CIs linked to a model with both dates populated. No time restriction.

```oql
SELECT PhysicalDevice AS d WHERE d.status = 'production' AND d.model_id != 0 AND ISNULL(d.model_end_of_support) != 1 AND ISNULL(d.model_eol) != 1
```

### Q33 Which production OS consumers have expired mainstream support?

Requires itop-endusers-devices and itop-virtualization-mgmt. Return servers, PCs and VMs with a linked mainstream date before today. For a smaller installation retain only eligible branches.

```oql
SELECT Server AS d WHERE d.status = 'production' AND d.os_end_of_support < CURRENT_DATE()
UNION SELECT PC AS d WHERE d.status = 'production' AND d.os_end_of_support < CURRENT_DATE()
UNION SELECT VirtualMachine AS d WHERE d.status = 'production' AND d.os_end_of_support < CURRENT_DATE()
```

### Q34 Which production OS consumers lack an OS version?

Requires itop-endusers-devices and itop-virtualization-mgmt. Return servers, PCs and VMs with an unset OSVersion key at any date. For a smaller installation retain only eligible branches.

```oql
SELECT Server AS d WHERE d.status = 'production' AND d.osversion_id = 0
UNION SELECT PC AS d WHERE d.status = 'production' AND d.osversion_id = 0
UNION SELECT VirtualMachine AS d WHERE d.status = 'production' AND d.osversion_id = 0
```

### Q35 Which production OS consumers have incomplete OS dates?

Requires itop-endusers-devices and itop-virtualization-mgmt. Return servers, PCs and VMs with a version key but at least one missing milestone, regardless of time. For a smaller installation retain only eligible branches.

```oql
SELECT Server AS d WHERE d.status = 'production' AND d.osversion_id != 0 AND (ISNULL(d.os_end_of_support) OR ISNULL(d.os_eol) OR ISNULL(d.os_eoesu))
UNION SELECT PC AS d WHERE d.status = 'production' AND d.osversion_id != 0 AND (ISNULL(d.os_end_of_support) OR ISNULL(d.os_eol) OR ISNULL(d.os_eoesu))
UNION SELECT VirtualMachine AS d WHERE d.status = 'production' AND d.osversion_id != 0 AND (ISNULL(d.os_end_of_support) OR ISNULL(d.os_eol) OR ISNULL(d.os_eoesu))
```

### Q36 Which devices use model 12?

Base. Return all linked physical devices, including non-production inventory, by Model ID without checking dates. Replace 12 with the target key.

```oql
SELECT PhysicalDevice AS d WHERE d.model_id = 12
```

### Q37 Which versions reach extended support or ESU expiry soon?

Base. Return versions with either later milestone on days 1 through 30. Review the two source dates to identify the trigger.

```oql
SELECT OSVersion AS v WHERE (v.eol > CURRENT_DATE() AND v.eol <= DATE_ADD(CURRENT_DATE(), INTERVAL 30 DAY)) OR (v.eoesu > CURRENT_DATE() AND v.eoesu <= DATE_ADD(CURRENT_DATE(), INTERVAL 30 DAY))
```

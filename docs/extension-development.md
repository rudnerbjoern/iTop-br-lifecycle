# Integrate br-lifecycle into another iTop 3.3 extension

## Choose a dependency boundary

A consumer of only native `Model.end_of_support` and `OSVersion.end_of_support`
needs the CMDB provider. If your feature uses `model_eol`, require the
lifecycle module as well. If the feature itself is optional, put its
deltas in a separate selectable bridge module. Leave the base extension
independent. Select the bridge only with both providers present.

For example, the following PHP array is the dependency part of a
`SetupWebPage::AddModule` definition for a PC bridge. Include the provider
of your custom class as another required dependency when applicable.

```php
<?php
$dependencies = [
    'itop-config-mgmt/3.3.0',
    'itop-endusers-devices/3.3.0',
    'br-lifecycle/3.3.0',
];
```

Pass this as the value of `'dependencies'`. A bridge specifically for PC
needs PC. For a module that also works without PC, use
`'itop-endusers-devices/3.3.0 || !(itop-endusers-devices/0.0.0)'` and
guard PC deltas with `_delta="if_exists"`. Guard PHP access independently
with `MetaModel::IsValidClass('PC')` and check user rights for lists.
See [module registration](../br-lifecycle/module.br-lifecycle.php).

## Display inherited model dates on another physical class

Suppose your provider already defines `LabAppliance` under `PhysicalDevice`.
It inherits `model_id`, `model_end_of_support` and `model_eol`. Inspect the
merged model first. The example assumes an existing `col:col2` and
`fieldset:ConfigMgmt:dates` with support at rank 40, plus an existing
search items container. It assumes `model_eol` is absent in both layouts.
Adapt the container IDs and ranks to your class. This is a class delta
inside `itop_design/classes`.

```xml
<class id="LabAppliance" _delta="must_exist">
    <presentation>
        <details>
            <items>
                <item id="col:col2" _delta="must_exist">
                    <items>
                        <item id="fieldset:ConfigMgmt:dates" _delta="must_exist">
                            <items>
                                <item id="model_eol" _delta="define">
                                    <rank>41</rank>
                                </item>
                            </items>
                        </item>
                    </items>
                </item>
            </items>
        </details>
        <search>
            <items>
                <item id="model_eol" _delta="define">
                    <rank>80</rank>
                </item>
            </items>
        </search>
    </presentation>
</class>
```

Check the inherited picker against the appliance's brand and final class.
A compatible Model type must exist. Assign two appliances to it, change
the model date once and check both forms and the search result. Add a
`default_search` item separately if it should be a default criterion.

## Project OS dates through an existing external key

Suppose `LabGuest` already has `osversion_id` targeting OSVersion and
has none of the following fields on itself or an ancestor. In its
`fields` section add these read-only projections. Do not duplicate them
on a Server, PC or VirtualMachine descendant.

```xml
<fields>
    <field id="os_end_of_support" xsi:type="AttributeExternalField" _delta="define">
        <extkey_attcode>osversion_id</extkey_attcode>
        <target_attcode>end_of_support</target_attcode>
    </field>
    <field id="os_eol" xsi:type="AttributeExternalField" _delta="define">
        <extkey_attcode>osversion_id</extkey_attcode>
        <target_attcode>eol</target_attcode>
    </field>
    <field id="os_eoesu" xsi:type="AttributeExternalField" _delta="define">
        <extkey_attcode>osversion_id</extkey_attcode>
        <target_attcode>eoesu</target_attcode>
    </field>
</fields>
```

Use the enclosing `itop_design` namespace declaration
`xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"` as in the
[extension XML](../br-lifecycle/datamodel.br-lifecycle.xml). Supply
dictionary labels and place the fields in milestone order. The PHP
device tab enumerates three classes. A separate class outside those
hierarchies needs its own relation display and OS audit scope.

## Add a scoped audit and a repeatable migration

For an independent OS consumer with `status` and `osversion_id` use a
separate category. This example assumes the hypothetical LabGuest class
and production state exist. Use the first query for the category and
the second for a rule with `valid_flag` set to `'false'`.

```oql
SELECT g,v FROM LabGuest AS g JOIN OSVersion AS v ON g.osversion_id = v.id
WHERE g.status = 'production' AND g.osversion_id != 0
```

```oql
SELECT g,v FROM LabGuest AS g JOIN OSVersion AS v ON g.osversion_id = v.id
WHERE g.status = 'production' AND g.osversion_id != 0
AND v.end_of_support < CURRENT_DATE()
```

The result contains linked production guests past mainstream support
before today. Test missing links and dates, today and an expired date.
For programmatic installation follow `InstallAuditCategoryRules` in
the installer. Its helpers are private. Check class availability, find
the category and rule by scoped name, then create only missing objects
with `MetaModel::NewObject` and `DBWrite`. Use a distinct local name
and decide explicitly how to preserve local edits on repeat runs.

For a migration owned by your module, implement its own
`ModuleInstallerAPI::AfterDatabaseCreation` hook following the
[upgrade gates](upgrade-and-migration.md). Check the previous module
version, skip fresh installs, copy only populated values into empty
targets and log conflicting IDs without overwriting native values.
Test a replay and switch all writers to the new field. Validate XML
fragments inside the actual provider model and test both assigned and
unassigned devices before deployment.

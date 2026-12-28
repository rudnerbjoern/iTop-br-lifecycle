# Maintain lifecycle dates and find linked devices

## Hardware lifecycle on a Model

1. Open a `Model` and verify its brand and device type. Set native
   `end_of_support` and the extension's `eol` independently. Save.
2. On each physical CI select the matching brand and model. Save the
   assignment. Check the [picker filters](data-model.md) if the model
   is unavailable.
3. Return to the model's native **Physical devices** tab. Follow a device
   link and check `model_end_of_support` and `model_eol` in its dates.

```mermaid
classDiagram
    Model "0..1" <-- "0..*" PhysicalDevice : model_id
    Model : end_of_support
    Model : eol
    PhysicalDevice : model_end_of_support
    PhysicalDevice : model_eol
```

iTop 3.3 provides `Model.physicaldevices_list` for installed physical
subclasses linked through `model_id`, subject to visibility. Neither
support dates nor production status restrict this reverse relationship.
The extension adds `PhysicalDevice.model_eol` and places it on the
[listed forms](data-model.md). Changing one model date affects the values
read by all devices still pointing to that model. For example, updating
Atlas S in the [sample fleet](practical-examples.md) affects both servers,
without a device import. Reassigning just one server changes its source.

## Operating system lifecycle on an OSVersion

Choose the OS family and version on each Server, PC or VirtualMachine.
On the shared OSVersion record maintain `end_of_support` for mainstream,
`eol` for extended support and `eoesu` for extended security updates.
Save the version, then reopen a device to check the three values.
Use evidence for each date and verify individual coverage separately.

```mermaid
classDiagram
    OSVersion "0..1" <-- "0..*" Server : osversion_id
    OSVersion "0..1" <-- "0..*" PC : osversion_id
    OSVersion "0..1" <-- "0..*" VirtualMachine : osversion_id
```

Changing a device's `osversion_id` moves it between version lists and
switches all three dates together. Correcting a date on the version
changes what every linked device reads. A version with only a mainstream
date still appears and can trigger a mainstream finding.

## How device date fields resolve

```mermaid
flowchart LR
    M["Model.end_of_support"] --> H["model_end_of_support"]
    N["Model.eol"] --> I["model_eol"]
    O["OSVersion.end_of_support"] --> J["os_end_of_support"]
    P["OSVersion.eol"] --> K["os_eol"]
    Q["OSVersion.eoesu"] --> L["os_eoesu"]
```

All five paths use `AttributeExternalField`. The first two use `model_id`
and the last three use `osversion_id`. A missing link leaves the
corresponding group without a source. A blank date on a linked master
leaves just that projection unknown. Look at the key before assuming
that a date is missing. The delivered audits require the corresponding
link and do not detect missing assignments.

## Devices using this OS version

The module's `datamodel` entry loads [OSVersionDevicesTab.php](../br-lifecycle/OSVersionDevicesTab.php).
`LifecycleOSVersionDevicesTab` extends `AbstractApplicationUIExtension`.
Its `OnDisplayRelations` hook accepts saved instances of `OSVersion`,
including in edit mode. It casts the record key to an integer and checks
Server, VirtualMachine and PC in that order with `MetaModel::IsValidClass`
and `UserRights::IsActionAllowed` for `UR_ACTION_READ`.

For version ID 41 with all three classes readable the generated OQL is

```oql
SELECT Server AS device WHERE device.osversion_id = 41
UNION SELECT VirtualMachine AS device WHERE device.osversion_id = 41
UNION SELECT PC AS device WHERE device.osversion_id = 41
```

Absent or unreadable classes contribute no branch. The PC and VM
providers are optional. A single eligible class needs no UNION. No branch
means no tab. With eligible classes but no assignments, the hook still
requests a list. No filter checks dates, status or organization here.
Normal iTop visibility still applies.

`DBObjectSearch::FromOQL` feeds a `DisplayBlock` in list mode. The hook
selects `br-lifecycle:OSVersion:Devices`, disables the menu and uses
`br_lifecycle_osversion_devices` as the table ID. The block ID ends in
the version key. Use the standard list links to open devices. iTop and
list settings determine columns. A multi-class UNION uses a common ancestor,
so the available columns may differ from a single-class list. The hook
specifies no fixed column set or custom navigation and catches no search or rendering exceptions.

## Troubleshoot a missing tab, row or date

| Symptom | Check | Expected distinction |
| --- | --- | --- |
| No OS tab | Save the version and verify class installation and read access | No eligible class suppresses the entire tab |
| One class missing | Check the module, class rights and visible organizations | Other eligible classes can still appear |
| Wrong devices | Compare `osversion_id` with the saved version ID | Same family alone is insufficient |
| Blank hardware date | Check `model_id` and then the model's dates | Assignment and completeness are separate |
| Device visible but absent from audits | Check production status, key, date, category and rule | Device lists have no production gate |
| Query or display error | Run the permitted branches separately in iTop and inspect the application log | The hook has no fallback list |

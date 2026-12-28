# Install br-lifecycle 3.3.0 on iTop 3.3

## Check the selected modules

The [manifest](../extension.xml) requires iTop 3.3.0 or later.
The [module registration](../br-lifecycle/module.br-lifecycle.php) declares one
visible, optional business module, `br-lifecycle/3.3.0`. These are its direct
dependencies. Use the iTop 3.3 model for the field names in this guide.

| Technical module | Minimum if selected | Setup constraint | Classes and impact if absent |
| --- | --- | --- | --- |
| `itop-config-mgmt` | 3.3.0 | Required | Supplies Model, OSVersion, PhysicalDevice, NetworkDevice and Server. Setup requires these classes. |
| `itop-datacenter-mgmt` | 3.3.0 | Optional | No Rack, Enclosure, PowerSource or PDU detail additions |
| `itop-endusers-devices` | 3.3.0 | Optional | No Phone, MobilePhone, IPPhone, Tablet, PC, Printer or Peripheral additions. No PC tab branch or PC OS audits on fresh setup. |
| `itop-storage-mgmt` | 3.3.0 | Optional | No StorageSystem, SANSwitch, TapeLibrary or NAS additions |
| `itop-virtualization-mgmt` | 3.3.0 | Optional | No VirtualMachine fields, tab branch or VM OS audits on fresh setup |

For example, `itop-storage-mgmt/3.3.0 || !(itop-storage-mgmt/0.0.0)`
accepts a compatible storage module or its absence. Selecting an older
storage module fails both alternatives. The same test applies independently
to the other three optional dependencies. Resolve the providers first so
their fields and presentation containers exist when setup merges the XML.

```mermaid
flowchart LR
    C["itop-config-mgmt"] --> L["br-lifecycle 3.3.0"]
    D["itop-datacenter-mgmt"] -.-> L
    E["itop-endusers-devices"] -.-> L
    S["itop-storage-mgmt"] -.-> L
    V["itop-virtualization-mgmt"] -.-> L
```

The solid arrow marks the required provider. Dashed arrows apply only
when selected. The audit installer also checks the runtime model for
`AuditRule` and `AuditDomain` separately. Neither is a module dependency.

## Install the release package

1. For an existing installation, back up the database, configuration and
   extension directory. Complete the [upgrade checks](upgrade-and-migration.md)
   before replacing files.
2. Download `br-lifecycle-v3.3.0.zip` and its `.sha256` from
   [GitHub Releases](https://github.com/rudnerbjoern/iTop-br-lifecycle/releases).
   Verify the checksum in the download directory.

    ```sh
    sha256sum --check br-lifecycle-v3.3.0.zip.sha256
    ```

3. Extract the package into the iTop `extensions/` directory. Check for
   `extensions/br-lifecycle/extension.xml` and
   `extensions/br-lifecycle/br-lifecycle/module.br-lifecycle.php`.
   Keep only one active copy of the module.
4. Run iTop setup, select **Datamodel: Lifecycle Management** with the
   required CMDB module and the optional modules you use. Complete setup.
   The registration supplies no sample inventory, settings or web service.
5. Check a saved model and OS version with known dates. Link a production
   server, compare its dates with the records and open both device lists.
   With audit classes available, expect 22 rules on a fresh base setup,
   35 with either PC or VM and 48 with both. Count nine physical rules
   plus thirteen for each available OS device class, including Server.
   Check the setup log for
   failed writes. See [audit creation gates](upgrade-and-migration.md).

## Troubleshoot installation

If setup cannot offer the module, verify the extracted paths, manifest
minimum and selected provider versions. If a form cannot merge, check the
exact date fieldset in the [class matrix](data-model.md). A present optional
class still needs the containers marked `must_exist`. For missing rows or
blank dates, follow the [device checks](device-relationships.md).

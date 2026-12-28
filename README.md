# iTop BR Lifecycle Management

Use `br-lifecycle` 3.3.0 to record hardware and operating system deadlines
once and find the devices affected by each date in iTop 3.3.

## Start with one production server

1. [Install the extension](docs/installation.md) and select **Datamodel: Lifecycle Management**.
2. On the server's `Model`, set **End of support** and **End Of Life** from
   the hardware policy. Open **Physical devices** to check the assignment.
3. On its `OSVersion`, use **End of support** for mainstream support,
   **End of Life** for extended support and **End of Extended Security Update**
   for the ESU deadline. Leave unknown dates blank. Check **Devices using
   this OS version**.
4. Open the server's date section. Verify each date against its source.
   Review the hardware and OS audits separately. An expired mainstream
   date alone can flag a server even during extended support.

**Upgrading to 3.3.0?** [Review the migration checklist](docs/upgrade-and-migration.md)
before setup. It covers the two deprecated fields, one-time copies and
custom audit queries that setup may overwrite.

## Guides for iTop 3.3

| Task | Guide |
| --- | --- |
| Select modules and diagnose setup | [Installation and compatibility](docs/installation.md) |
| Define milestones and support coverage | [Lifecycle terminology](docs/lifecycle-terminology.md) |
| Trace fields, filters and inheritance | [Architecture and data model](docs/data-model.md) |
| Maintain dates and investigate missing devices | [Hardware, operating systems and linked devices](docs/device-relationships.md) |
| Interpret production findings | [Audit categories and rule matrix](docs/audit-rules.md) · [Date boundaries](docs/date-windows.md) |
| Query the CMDB | [OQL cookbook](docs/oql-examples.md) |
| Plan replacements and upgrades | [Worked inventory and reporting metrics](docs/practical-examples.md) |
| Adapt data flows | [Upgrade and integration examples](docs/upgrade-and-migration.md) |
| Extend another device class | [Extension development](docs/extension-development.md) |

## Version selection

Use the branch in this table for your installation. Follow the versioned
links directly. References to `main` in older guides can point to the
3.3 model even when the guide covers an earlier iTop release.

| iTop line | Source |
| --- | --- |
| 3.3.x | [main](https://github.com/rudnerbjoern/iTop-br-lifecycle/tree/main) |
| 3.2.x | [itop/3.2](https://github.com/rudnerbjoern/iTop-br-lifecycle/tree/itop/3.2) |
| 2.7 (from 2.7.5) and 3.1 | [itop/2.7](https://github.com/rudnerbjoern/iTop-br-lifecycle/tree/itop/2.7) |

## License and translations

Copyright (c) 2023-2026 Björn Rudner. See the [license](LICENSE).

The module ships English, German and Russian dictionaries. Thanks to
[Konstantin Nikulin](https://github.com/apollo2k4) for the Russian translation.

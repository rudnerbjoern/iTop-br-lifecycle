# Lifecycle terminology in br-lifecycle 3.3.0

A milestone is a date on a shared CMDB record. A vendor may use “end of
life” for end of sales, maintenance or all service. Record which event
your source describes before mapping it. In this extension the meaning
of `eol` depends on the class.

## Milestone and migration matrix

| Abbreviation | Full name | Meaning here | Class | Attribute | Origin | Deprecated attribute | Replacement | Practical use |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| EoL | End of Life | Hardware life boundary chosen for the model | Model | `eol` | Extension | — | — | Plan replacement |
| EoSL | End of Service Life | Hardware support deadline used by EoSL rules | Model | `end_of_support` | Native | `Model.eosl` | `Model.end_of_support` | Review maintenance cover |
| — | End of Support | The native **End of support** label covers model service or OS mainstream support | Model or OSVersion | `end_of_support` | Native | — | — | Choose the source class before reporting |
| EoMSS | End of Mainstream Support | End of the standard OS support phase | OSVersion | `end_of_support` | Native | `OSVersion.eomss` | `OSVersion.end_of_support` | Start upgrade or coverage review |
| EoL | End of Extended Support / End of Life | OS extended support deadline | OSVersion | `eol` | Extension | — | — | Schedule transition off extended support |
| EoESU | End of Extended Security Updates | Last recorded boundary for additional security updates | OSVersion | `eoesu` | Extension | — | — | Review purchased security update coverage |

## Which dates belong together?

```mermaid
flowchart TB
    H["Model"] --> A["End of support (EoSL)"]
    H --> B["Hardware EoL"]
    O["OSVersion"] --> C["Mainstream ends"]
    C -.-> D["Extended support ends (EoL)"]
    D -.-> E["Extended security updates end"]
```

Hardware dates are independent. The dashed path shows a possible OS
support sequence. The extension neither calculates the next date nor
enforces chronological order. Use independent evidence for each milestone.
A blank date means unknown. A later date
on a shared OS version says nothing about whether an individual device,
organization or contract qualifies. Check the applicable agreement before
deciding that an upgrade can wait.

When the only evidence is an extended support date, enter it as
`OSVersion.eol` and leave mainstream support blank. Use the
[quality queries](oql-examples.md) to review incomplete or unexpected
sequences and the [migration guide](upgrade-and-migration.md) for old fields.

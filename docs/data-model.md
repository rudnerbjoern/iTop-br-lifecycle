# Architecture and data model for iTop 3.3

The [module](../br-lifecycle/module.br-lifecycle.php) extends existing
classes through [XML deltas](../br-lifecycle/datamodel.br-lifecycle.xml).
It registers a [PHP relation tab](../br-lifecycle/OSVersionDevicesTab.php)
and runs `LifeCycleManagementInstaller` at setup. The dictionaries supply
labels. The extension defines no new CI class, external key or background
date calculation. The native reference is the
[iTop 3.3.0 model](https://github.com/Combodo/iTop/tree/3.3.0/datamodels/2.x).

## Inheritance paths

```mermaid
classDiagram
    Typology <|-- Model
    Typology <|-- OSVersion
    FunctionalCI <|-- PhysicalDevice
    FunctionalCI <|-- VirtualDevice
    VirtualDevice <|-- VirtualMachine
    PhysicalDevice <|-- ConnectableCI
    PhysicalDevice <|-- PowerConnection
    PhysicalDevice <|-- TelephonyCI
    ConnectableCI <|-- DatacenterDevice
    ConnectableCI <|-- PC
    DatacenterDevice <|-- Server
    DatacenterDevice <|-- NetworkDevice
```

Read from parent to child. Physical subclasses inherit the model link and
both model dates. A VM follows the virtual branch. The three OS consumers
declare their OS links separately. The following tables cover the lifecycle
contract and its selection keys. Unrelated inventory fields are outside scope.

## Class matrix and form placement

`Required` means `_delta="must_exist"` and `Optional` means `_delta="if_exists"`.
Each row names the provider after the `itop-` prefix. In the Details column,
**H** places inherited `model_eol` at rank 41. **O** places `os_eol` and
`os_eoesu` at 51/52 on Server and PC or 21/22 on VirtualMachine.
**S** selects `col:col2` → `fieldset:Server:Date` and **C** selects
`col:col2` → `fieldset:ConfigMgmt:dates`. Each addition follows its native
support date. A dash in Fields means a presentation-only delta.

| Class | Purpose | Direct parent | Provider | Delta | Fields defined here | Details |
| --- | --- | --- | --- | --- | --- | --- |
| Model | Hardware reference | Typology | config-mgmt | Required | `eol`, `eosl` (deprecated) | Master |
| OSVersion | OS release | Typology | config-mgmt | Required | `eomss` (deprecated), `eol`, `eoesu` | Master |
| PhysicalDevice | Shared physical CI | FunctionalCI | config-mgmt | Required | `model_eol` | No layout change |
| NetworkDevice | Network equipment | DatacenterDevice | config-mgmt | Required | — | S H |
| Server | Physical host | DatacenterDevice | config-mgmt | Required | `os_eol`, `os_eoesu` | S H O |
| Rack | Equipment rack | PhysicalDevice | datacenter-mgmt | Optional | — | C H |
| Enclosure | Chassis | PhysicalDevice | datacenter-mgmt | Optional | — | C H |
| PowerSource | Supply | PowerConnection | datacenter-mgmt | Optional | — | C H |
| PDU | Power distributor | PowerConnection | datacenter-mgmt | Optional | — | C H |
| Phone | Telephone | TelephonyCI | endusers-devices | Optional | — | C H |
| MobilePhone | Mobile handset | TelephonyCI | endusers-devices | Optional | — | C H |
| IPPhone | IP handset | TelephonyCI | endusers-devices | Optional | — | C H |
| Tablet | Tablet computer | PhysicalDevice | endusers-devices | Optional | — | C H |
| PC | Workstation | ConnectableCI | endusers-devices | Optional | `os_eol`, `os_eoesu` | C H O |
| Printer | Print device | ConnectableCI | endusers-devices | Optional | — | C H |
| Peripheral | Accessory | PhysicalDevice | endusers-devices | Optional | — | C H |
| StorageSystem | Storage array | DatacenterDevice | storage-mgmt | Optional | — | C H |
| SANSwitch | Storage switch | DatacenterDevice | storage-mgmt | Optional | — | C H |
| TapeLibrary | Tape system | DatacenterDevice | storage-mgmt | Optional | — | C H |
| NAS | Network storage | DatacenterDevice | storage-mgmt | Optional | — | S H |
| VirtualMachine | Virtual guest | VirtualDevice | virtualization-mgmt | Optional | `os_eol`, `os_eoesu` | C O |

## Attribute matrix and ownership

All stored dates below are nullable `AttributeDate` values with an empty
default. Extension SQL column names equal the field codes. External
fields are `AttributeExternalField` projections with no independently
writable date, mandatory input or local default. Missing sources can
leave them blank. OS consumer means Server, PC or VirtualMachine.

| Declaring class | Code | Type and origin | Source or constraint |
| --- | --- | --- | --- |
| Model | `end_of_support` | Native date | Hardware support |
| Model | `eol` | Extension date | Hardware EoL |
| Model | `eosl` | Deprecated extension date | Migration source only |
| OSVersion | `end_of_support` | Native date | Mainstream |
| OSVersion | `eol` | Extension date | Extended |
| OSVersion | `eoesu` | Extension date | Security updates |
| OSVersion | `eomss` | Deprecated extension date | Migration source only |
| PhysicalDevice | `model_id` | Native AttributeExternalKey | Optional Model, no explicit default |
| PhysicalDevice | `model_end_of_support` | Native external field | `model_id` → `Model.end_of_support` |
| PhysicalDevice | `model_eol` | Extension external field | `model_id` → `Model.eol` |
| Each OS consumer | `osversion_id` | Native AttributeExternalKey | Optional OSVersion, no explicit default |
| Each OS consumer | `os_end_of_support` | Native external field | `osversion_id` → `OSVersion.end_of_support` |
| Each OS consumer | `os_eol` | Extension external field | `osversion_id` → `OSVersion.eol` |
| Each OS consumer | `os_eoesu` | Extension external field | `osversion_id` → `OSVersion.eoesu` |
| Model | `physicaldevices_list` | Native AttributeLinkedSet | Reverse of `PhysicalDevice.model_id` |
| OSVersion | `ospatches_list` | Native AttributeLinkedSet | Reverse of `OSPatch.osversion_id`, separate from the PHP device tab |

Both reference classes inherit required `name` from `Typology`.
Model also requires `brand_id` (Brand key) and `type` (device class).
OSVersion requires `osfamily_id` (OSFamily key). Use a unique name within
the brand or OS family respectively. A network device's native
`ios_end_of_support` uses `iosversion_id` and IOSVersion, outside the
OSVersion rules.

## Native assignment filters

For a physical device select its brand first. The model picker requires
a matching brand **and** the actual device class. For example, a Server
model will not appear for a PC of the same brand.

```oql
SELECT Model WHERE brand_id=:this->brand_id AND type=:this->finalclass
```

For Server, PC and VirtualMachine select the OS family first.

```oql
SELECT OSVersion WHERE osfamily_id = :this->osfamily_id
```

These are contextual filters. iTop supplies `:this` from the device form.
They do not test lifecycle dates.

## Presentation and search deltas

| Class | Details | Search | Default search | Summary |
| --- | --- | --- | --- | --- |
| Model | `eol` 26 | `eol` 41 | `eol` 41 | `eol` 22 |
| OSVersion | `eol` 31, `eoesu` 32 | `end_of_support` 30, `eol` 31, `eoesu` 32 | `eol` 31, `eoesu` 32 | `osfamily_id` 10, `end_of_support` 20, `eol` 30, `eoesu` 40 |

The native support field already exists. The extension adds no default list
columns and changes no device search layout. Choose extra columns in list
settings. Deprecated dates have no presentation entries in the delta.

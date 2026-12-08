# ReUI v1 component APIs and registry inventory

Each documented component has an implementation entry and an example inventory. APIs come from source embedded in the v1 registry. The selected payload can bundle several local modules, which have their own exports and prop contracts. Registry dependency URLs may refer to a different generation. Resolve against the v1 item before installing or comparing code.

- [Shared and complex UI](shared.md)
- [Radix UI components](radix.md)
- [Base UI components](base.md)
- [Animated components](motion.md)
- [Registry manifest](registry.json) includes direct dependencies, child registry references, file targets, imports, exports and declared prop keys for the inspected items.
- [Guides and block families](../reui-catalog.md) includes installation, theme, RTL and public blocks.

## Coverage notes

- The manifest records 660 distinct IDs gathered from documented components, example commands, public blocks and reachable ReUI child references. 658 v1 JSON payloads were available.
- Two references, `meter` and `number-field`, returned HTTP 404. Their documented Base UI equivalents are `base-meter` and `base-number-field` in the fetched dependency tree.
- The `file-upload` root only declares an empty target. The example payloads contain the `use-file-upload` hook and the actual compositions. See [File Upload](shared.md#file-upload).
- Prop keys in the component references describe local overrides. Native element props and upstream primitive props are inherited from the related local component or dependency.

## Lookup

Open only the relevant family file. For a particular auxiliary module or example, search the registry manifest for the item or exported symbol. The item URL at the top of each record can supply the full source and type definitions.

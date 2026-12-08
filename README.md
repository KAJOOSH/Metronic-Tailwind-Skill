# Metronic Tailwind Agent Skill

Version 1.0.0

An independent Agent Skill for developing and maintaining Metronic Tailwind HTML, Metronic React (Vite), standalone KTUI, and ReUI v1 projects. It identifies the installed edition and points the agent to the corresponding components, integration guidance and APIs.

## Install in Codex

Copy the entire `metronic-tailwind` directory from this release or the extracted skill ZIP to your project's `.agents/skills/` directory. The resulting entry should be `.agents/skills/metronic-tailwind/SKILL.md`. Invoke the skill from that project with `$metronic-tailwind`. [Codex skill documentation](https://developers.openai.com/codex/skills/)

## Example requests

- Use `$metronic-tailwind` to integrate KTUI DataTable into this Metronic HTML project using its existing API and theme.
- Use `$metronic-tailwind` to add a ReUI v1 Data Grid to this Metronic React/Vite dashboard using existing components.
- Use `$metronic-tailwind` to fix RTL dropdown placement and dark-mode persistence in the installed Metronic edition.

## Documentation coverage

The [source index](metronic-tailwind/references/docs-index.md) covers 277 public documentation pages. It identifies the canonical component API, the official framework guide and known gaps in upstream links. The [ReUI v1 catalog](metronic-tailwind/references/reui-catalog.md) includes 106 checked registry payloads and references for public blocks. The [dependency map](metronic-tailwind/references/dependencies.md) documents common version and API mismatches.

## Release

The release repository consists of this README and the `metronic-tailwind/` directory. To distribute the standalone skill from GitHub, publish the repository and attach the skill ZIP as a release asset. Use the same version in the release tag and the skill metadata. A listing in the OpenAI plugin directory uses OpenAI's plugin packaging and publishing workflow. [Agent Skills specification](https://agentskills.io/specification) · [OpenAI skill distribution](https://developers.openai.com/codex/skills/)

## Attribution and licensing

Metronic, KTUI and ReUI are KeenThemes products. This independent skill contains original workflow guidance and links to upstream resources. Metronic product files are obtained separately under the applicable license. KTUI is published under its upstream MIT license. The publisher selects the license for this skill's original files before distributing them under an open-source license. [Metronic licensing](https://keenthemes.com/metronic/tailwind/docs/getting-started/license) · [KTUI repository](https://github.com/keenthemes/ktui) · [ReUI v1 documentation](https://v1.reui.io/docs)

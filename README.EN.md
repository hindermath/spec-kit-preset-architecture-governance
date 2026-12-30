# Architecture Governance

[Deutsch](README.md) · [User guide](docs/user-guide.EN.md) · [Technical reference](README.md#technische-referenz--technical-reference)

Describe how parts of a system work together and why you connect them this way.

## Before you start

Use a project already set up with Spec Kit `>=0.8.0`. Open the folder containing `.specify`. Check the path with `Get-Location` in PowerShell 7 or `pwd` in Bash.

Run `specify preset list`. If the preset is present, check its version with `specify preset info architecture-governance`. This guide covers **v0.6.7**. If your project uses a different version, check with your team before updating.

## Installation

If the preset is missing, check the [installation instructions and alternatives](README.md#preset-install), the [requirements](preset.yml), the project rules and the approved archive first. Use the following command once, with permission, in PowerShell 7 or Bash. Priority 20 controls how Spec Kit combines templates.

```text
specify preset add --from https://github.com/hindermath/spec-kit-preset-architecture-governance/archive/refs/tags/v0.6.7.zip --priority 20
```

[Verify the installed version and template](docs/user-guide.EN.md#start). If the selected source differs from the one you expect, [check the installation](docs/user-guide.EN.md#help) before continuing.

## Example

A scanner sends item numbers to a warehouse. Trace the data from the device to storage. Identify where the system checks external data. Explain the decision and give an alternative.

[Try the worked example](docs/user-guide.EN.md#example) · [Check commands and roles](docs/user-guide.EN.md#routing)

[Release](https://github.com/hindermath/spec-kit-preset-architecture-governance/releases/tag/v0.6.7) · [Version notes v0.6.7](docs/release-0.6.7-validation.md) · [Earlier record v0.6.4](docs/release-0.6.4-validation.md)

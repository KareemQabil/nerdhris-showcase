# nerdHRIS Showcase

Public-safe case study for nerdHRIS, an Arabic-first human resources information system direction.

This repo is focused on interface proof, module clarity, and system framing. The screenshots come from a safe demo-oriented local copy so the public layer can show real application surfaces without exposing employee data, credentials, or business-specific HR policy logic.

## Supporting docs

- [Module notes](docs/module-notes.md)
- [Public scope](docs/public-scope.md)

![nerdHRIS foundation map](assets/infographics/overview.svg)

## What this showcase demonstrates

- Arabic-first internal-system shell
- employee records and directory structure
- payroll review surface
- product framing for attendance, settings, and organizational operations

## What this repo proves publicly

- the product direction is centered on real internal operations, not generic dashboard styling
- employees and payroll are already treated as distinct workflow modules
- the Arabic-first shell is part of the product identity from the start

## Product framing

nerdHRIS is aimed at the foundational HR workflow layer:

- employee records need to be navigable and operationally useful
- attendance needs to sit close to staffing reality
- payroll review needs visible cycle state, not hidden spreadsheets
- settings, policies, departments, and roles need a coherent administrative home

## Module relationship

```mermaid
flowchart LR
    A[Settings and company structure] --> B[Employees]
    B --> C[Attendance]
    C --> D[Payroll]
    A --> E[Roles and policy controls]
```

## Screenshot walkthrough

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/screenshots/nerdhris-dashboard.png" alt="nerdHRIS dashboard" width="100%" />
      <br />
      <strong>1. Dashboard shell</strong>
      <br />
      The dashboard establishes the workspace pattern: Arabic-first layout, module overview, and internal-system framing rather than generic admin styling.
    </td>
    <td width="50%" valign="top">
      <img src="assets/screenshots/nerdhris-employees.png" alt="nerdHRIS employees directory" width="100%" />
      <br />
      <strong>2. Employees directory</strong>
      <br />
      The employee surface is where the product starts proving HR depth. Directory state, staffing records, and profile-oriented operations are positioned as the center of the system.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/screenshots/nerdhris-payroll.png" alt="nerdHRIS payroll surface" width="100%" />
      <br />
      <strong>3. Payroll overview</strong>
      <br />
      Payroll is treated as its own working module with cycle framing and review orientation, which is a stronger signal than a generic finance widget.
    </td>
  </tr>
</table>

## Foundation-first scope

The public evidence is intentionally narrow but coherent:

- settings and organizational structure set the system boundary
- employees establish the operational record layer
- attendance is implied as the bridge between people data and payroll state
- payroll closes the loop as a working administrative output, not a decorative summary

## What the screenshots prove

- the system already has a coherent Arabic-first internal workspace shell
- employees and payroll are handled as real modules, not placeholder cards
- the public layer is tied to internal-system concerns rather than generic dashboard aesthetics
- the HR product direction is foundation-first and operationally structured

## Public vs private boundary

Public here:

- screenshots from the demo-safe surface
- product framing
- module and architecture narrative

Kept private by design:

- real employee data
- production access rules
- business-specific HR policy logic
- deployment configuration and credentials

## What can be added later

Future public-safe additions can include:

- attendance screenshots
- employee detail flows
- deeper notes around session handling, demo mode, and data boundaries

## Related direction

- Main profile: [KareemQabil](https://github.com/KareemQabil)
- Portfolio: [kerimqabil.me](https://kerimqabil.me)

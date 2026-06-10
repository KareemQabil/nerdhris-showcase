# nerdHRIS Showcase

Public-safe case study and screenshot showcase for nerdHRIS, an Arabic-first human resources information system direction.

This repo focuses on interface proof and module clarity. It uses real screenshots captured from a safe local copy running with its demo-session path, so the public surface shows actual application behavior without exposing employee data, secrets, or business-specific policies.

## Supporting docs

- [Module notes](docs/module-notes.md)
- [Public scope](docs/public-scope.md)

![nerdHRIS foundation map](assets/infographics/overview.svg)

## What this showcase covers

- Dashboard overview
- Employee directory
- Payroll overview
- Product framing for attendance, settings, and HR operations

## Why this product exists

nerdHRIS is aimed at the practical foundation of internal HR operations:

- keeping employee records clear and navigable
- making attendance and daily activity visible
- preparing payroll from structured operational inputs
- giving settings, departments, roles, and policies a coherent home

## Who this product is for

- HR administrators who maintain employee records and organizational structure
- operations or department managers who need employee and attendance visibility
- payroll operators who need a clear run-state and review surface

## Product direction

nerdHRIS is structured around practical HR operations rather than decorative UI:

- employee master records
- attendance visibility
- payroll cycle handling
- settings, policy, and organizational structure
- Arabic-first dashboard and workspace patterns

## Module map

| Module | Public signal available here |
| --- | --- |
| Settings | Named in the dashboard and system map |
| Employees | Real screenshot in this repo |
| Attendance | Present in the route structure and module framing |
| Payroll | Real screenshot in this repo |
| Session and auth flow | Present in the app structure, not shown publicly here |
| Device or webhook integration path | Present in the code surface, not shown publicly here |

## Module dependency map

```mermaid
flowchart LR
    A[Settings] --> B[Employees]
    B --> C[Attendance]
    C --> D[Payroll]
    A --> E[Company structure and roles]
    B --> F[Employee lifecycle]
    D --> G[Payroll runs and payslip review]
```

## Rollout path

```mermaid
flowchart TD
    A[Foundation modules] --> B[Settings]
    A --> C[Employees]
    A --> D[Attendance]
    A --> E[Payroll]
    C --> F[Employee directory and profiles]
    D --> G[Daily logs and anomalies]
    E --> H[Payroll cycles and review]
```

## Screenshot gallery

### Dashboard

Shows the Arabic-first dashboard shell, readiness framing, and top-level operational overview.

![nerdHRIS dashboard](assets/screenshots/nerdhris-dashboard.png)

### Employees directory

Shows the employee list surface with Arabic content, directory status, and staffing overview.

![nerdHRIS employees](assets/screenshots/nerdhris-employees.png)

### Payroll overview

Shows the payroll page, cycle state, and payroll-run framing.

![nerdHRIS payroll](assets/screenshots/nerdhris-payroll.png)

## What the evidence proves

- the product already has a coherent Arabic-first shell rather than isolated demo pages
- employees and payroll are treated as operational modules with their own page-level framing
- the public proof is tied to realistic internal-system concerns, not generic admin UI styling
- the system direction is foundation-first: settings, employees, attendance, and payroll before expansion

## Public vs private boundary

Public here:

- screenshots from the demo-safe surface
- product and module framing
- architecture-level narrative

Kept private by design:

- real employee data
- production access rules
- business-specific HR policy logic
- internal credentials and deployment configuration

## What can be added later

Future public-safe additions can include:

- sanitized screenshots for attendance or employee-detail flows
- an architecture note around session handling, demo mode, and data boundaries
- public documentation around Arabic-first HR workspace patterns

## Related direction

- Main profile: [KareemQabil](https://github.com/KareemQabil)
- Portfolio: [kerimqabil.me](https://kerimqabil.me)

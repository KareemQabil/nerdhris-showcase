# nerdHRIS Showcase

Public-safe case study and screenshot showcase for nerdHRIS, an Arabic-first human resources information system direction.

This repo focuses on interface proof and module clarity. It uses real screenshots captured from a safe local copy running with its demo-session path, so the public surface shows actual application behavior without exposing employee data, secrets, or business-specific policies.

## What this showcase covers

- Dashboard overview
- Employee directory
- Payroll overview
- Product framing for attendance, settings, and HR operations

## Product direction

nerdHRIS is structured around practical HR operations rather than decorative UI:

- employee master records
- attendance visibility
- payroll cycle handling
- settings, policy, and organizational structure
- Arabic-first dashboard and workspace patterns

## Module map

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

## Related direction

- Main profile: [KareemQabil](https://github.com/KareemQabil)
- Portfolio: [kerimqabil.me](https://kerimqabil.me)

# Custom CMS — .NET / C#

ASP.NET Core, EF Core, Orchard Core, and Umbraco for Microsoft-stack back offices.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Format](https://img.shields.io/badge/format-SKILL.md-blue)
![Language](https://img.shields.io/badge/language-English%20%2F%20فارسی-blue)
![Updated](https://img.shields.io/badge/updated-December%202026-purple)
![Pack](https://img.shields.io/badge/pack-product--cms--skills-orange)

> **در یک نگاه:** CMS اختصاصی دات‌نت: ASP.NET Core، EF Core، Orchard Core و Umbraco با Identity و 2FA.

## Why this exists

.NET is the strongest choice when the buyer already runs Microsoft infrastructure: Entra ID/AD, SQL Server, IIS, Azure, or an ERP with a .NET SDK. ASP.NET Core gives you Identity, authorization, configuration, DI, logging, health checks, and a mature ORM; Orchard Core and Umbraco add CMS primitives (content types, media, workflows, multi-tenancy, localization) that would take months to rebuild.

## When to use it

- An internal or enterprise back office with Entra ID/AD, SSO, granular approvals, or ERP/CRM integration.
- A team already on .NET, Windows/IIS, SQL Server, or Azure that must own the deployment.
- Extending Orchard Core for multi-tenant content, workflows, and modular features, or Umbraco for an editor-first site.
- A content app needing Identity, 2FA, resource-level authorization, audit, and background jobs.
- A vertical product (clinic, school, publisher, real-estate) sold to Microsoft-infrastructure companies, or a Blazor admin where server-rendered pages are too limited.

## What it covers

- Non-negotiables
- Stack and version baseline
- Architecture and folder structure
- Content modeling
- Auth and authorization
- Security checklist
- Performance
- Persian/RTL and i18n
- Deployment and operations
- Admin panel/editor UX
- Build vs buy
- Marketplace/productization notes
- Common pitfalls

## How an agent uses it

This is an operating procedure, not a checklist dump. Given a real project, the agent will:

1. Ask the intake questions it cannot infer from the repository.
2. Propose architecture and a file tree before writing files.
3. Build in slices, with lint and tests after each slice.
4. Finish against the definition of done below and report what is still open.

## Definition of done

- [ ] Threat model, data classification, tenancy boundary, and admin hostname documented.
- [ ] `dotnet build --locked-mode`, tests, `dotnet list package --vulnerable`, and a clean publish pass in CI.
- [ ] Identity: 2FA enforced, lockout, confirmed email, no public signup; `__Host-admin`/Secure/HttpOnly/SameSite verified; Data Protection keys persisted/shared.
- [ ] Resource authorization on every by-ID route (404 across tenants); DTO binding only, unknown JSON rejected, no over-posting.
- [ ] Antiforgery on every cookie-auth write (including Minimal APIs); login CSRF covered.
- [ ] Rich text sanitized with an allowlist; CSP/HSTS/nosniff/Referrer-Policy configured; uploads re-encoded, pixel-capped, private, non-executable, safely served.
- [ ] EF migrations reviewed, bundled, locked, restore-tested; no `EnsureCreated`; top queries planned/indexed, keyset pagination, no N+1, p95 budgets met.
- [ ] RTL admin, Vazirmatn self-hosted, `PersianCalendar` display, Toman/Rial labels, localized validation.
- [ ] `/healthz` + `/readyz`, Serilog/OTel, alerts, graceful shutdown; Docker/IIS reproducible; secrets from env/Key Vault; no debug mode; backup/restore drill passed with RPO/RTO.
- [ ] Admin UX: revisions, preview, schedule, media alt text, publish checklist.
- [ ] Orchard/Umbraco (if used) upgraded via supported paths; no forked admin.
- [ ] Docs: install, env, admin, editor, upgrade, backup, incident contacts.
- [ ] If sold: binaries/source, license with offline grace, demo reset, support SLA, no secrets in the package.

## Install

```bash
# Shared agent skills directory
git clone https://github.com/navidamirnejat-design/custom-cms-dotnet.git ~/.agents/skills/custom-cms-dotnet

# Claude Code
git clone https://github.com/navidamirnejat-design/custom-cms-dotnet.git ~/.claude/skills/custom-cms-dotnet
```

Start a new session so the skill is discovered. To update later:

```bash
git -C ~/.agents/skills/custom-cms-dotnet pull
```

## Use it

Ask naturally — the skill description contains Persian and English triggers:

- یک پنل ادمین ASP.NET Core برای این سازمان بساز
- دسترسی‌ها و 2FA را در این پروژه .NET بررسی کن
- Orchard Core را برای این مدل محتوا توسعه بده

Or name it explicitly: *"Use the `custom-cms-dotnet` skill on this project."*

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | The skill itself — this is what the agent loads |
| `CHANGELOG.md` | Version history and behavior changes |
| `LICENSE` | MIT |

## Related skills

- [`custom-cms-other-stacks`](https://github.com/navidamirnejat-design/custom-cms-other-stacks) — Custom CMS — Rails, Phoenix, Spring
- [`custom-cms-php-laravel`](https://github.com/navidamirnejat-design/custom-cms-php-laravel) — Custom CMS — PHP / Laravel

Part of the [`product-cms-skills`](https://github.com/navidamirnejat-design/product-cms-skills) pack.

## License

MIT © 2026 [Navid Amirnejat](https://github.com/navidamirnejat-design)

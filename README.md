# Fortinet Azure SD-WAN IPsec

[![docs](https://github.com/berkeleyo/fortinet-azure-sdwan-ipsec/actions/workflows/docs.yml/badge.svg)](https://github.com/berkeleyo/fortinet-azure-sdwan-ipsec/actions/workflows/docs.yml)
[![ps-ci](https://github.com/berkeleyo/fortinet-azure-sdwan-ipsec/actions/workflows/powershell-ci.yml/badge.svg)](https://github.com/berkeleyo/fortinet-azure-sdwan-ipsec/actions/workflows/powershell-ci.yml)

Documentation site: https://berkeleyo.github.io/fortinet-azure-sdwan-ipsec/

This repository is an implementation-oriented reference for planning and operating Fortinet SD-WAN over IPsec in Azure. It focuses on architecture decisions, deployment sequencing, validation runbooks, and troubleshooting.

## Repository scope

Implemented in this repository:
- architecture and deployment documentation for hub, vWAN, and dual-site patterns
- operational runbook and troubleshooting workflows
- PowerShell script lint workflow in GitHub Actions
- local docs build and script-lint helpers under scripts

Not implemented in this repository:
- automated live Azure or FortiGate deployment
- committed environment-specific credentials or configuration
- direct mutation of production infrastructure from CI

## Reproducible validation

PowerShell script linting:

```powershell
pwsh ./scripts/Invoke-PowerShellLint.ps1
```

Documentation build validation:

```powershell
python -m venv .venv
./.venv/Scripts/python -m pip install --upgrade pip
./.venv/Scripts/python -m pip install mkdocs-material pymdown-extensions mkdocs-glightbox mkdocs-git-revision-date-localized-plugin
pwsh ./scripts/Invoke-DocsBuild.ps1 -PythonPath ./.venv/Scripts/python
```

## Primary docs

- docs/ARCHITECTURE.md
- docs/DEPLOYMENT_GUIDE.md
- docs/OPERATIONAL_RUNBOOK.md
- docs/TROUBLESHOOTING.md
- docs/FAQ.md

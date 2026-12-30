<p align="center"><img src="docs/presentation/images/banner-en.png" alt="Viettel SInvoice for WHMCS: WHMCS addon that issues Vietnamese e-invoices through Viettel SInvoice when a bill is paid"></p>

# Viettel SInvoice for WHMCS

**English** · [Tiếng Việt](README.vi.md)

Companies in Vietnam must issue an electronic invoice for what they sell. This addon sends a paid WHMCS invoice to Viettel SInvoice, stores the transaction UUID and checks again later when Viettel's answer was unclear. Staff can also issue, retry or poll an invoice by hand.

**Showcase**: [features, flow, components](docs/presentation/SHOWCASE.md) · **Overview deck**: [PowerPoint](docs/presentation/whmcs-viettel-sinvoice-en.pptx), [PDF](docs/presentation/whmcs-viettel-sinvoice-en.pdf)

<p align="center"><img src="docs/presentation/images/features-en.png" alt="What it does: Automatic issue; By hand; Reconcile; Three sign-in modes; Careful transport; Two languages"></p>

## How it works

<p align="center"><img src="docs/presentation/images/flow-en.png" alt="Paid → Send → Record → Reconcile"></p>

## Overview

[![CI](https://github.com/hitechcloudvn/whmcs-viettel-sinvoice/actions/workflows/ci.yml/badge.svg)](https://github.com/hitechcloudvn/whmcs-viettel-sinvoice/actions/workflows/ci.yml) [GitHub](https://github.com/hitechcloudvn/whmcs-viettel-sinvoice) · [GitLab](https://gitlab.com/hitechcloudvn/whmcs-viettel-sinvoice)

This addon integrates WHMCS with Viettel SInvoice (`vinvoice.viettel.vn`) for Vietnamese electronic invoice issuance. It can issue invoices automatically when WHMCS fires `InvoicePaid`, supports manual admin issuance/retry/poll actions, and reconciles ambiguous Viettel responses by persisted `transactionUuid`.

## Requirements

- WHMCS 8.x/9.x compatible addon environment.
- PHP with cURL and JSON extensions.
- Viettel SInvoice API credentials and active invoice template/series.
- VND invoices only.

## Features

- WHMCS addon lifecycle: activate, deactivate, upgrade, and admin output.
- `InvoicePaid` auto-issue hook.
- `DailyCronJob` pending-record polling.
- Manual admin actions: issue, retry, poll, poll pending.
- Local table `mod_viettel_sinvoice_invoices` for UUID/state tracking.
- API-key, Basic Auth, and token-cookie authentication modes.
- Strict TLS verification, bounded timeouts, and redacted WHMCS module logs.
- Bilingual admin UI and messages (English / Vietnamese).

## Installation

Copy this directory to `modules/addons/viettel_sinvoice/`, activate the addon in WHMCS, and configure the settings. See [`docs/INSTALLATION.md`](docs/INSTALLATION.md).

## Configuration

Configure Viettel credentials, seller information, invoice template/series, VAT defaults, and buyer tax-code rules. See [`docs/CONFIGURATION.md`](docs/CONFIGURATION.md).

## Releases

Release packages are built and published automatically by CI/CD when a `v*` tag is pushed. Do not build locally. Download from [GitHub Releases](https://github.com/hitechcloudvn/whmcs-viettel-sinvoice/releases).

## Support

- Commercial support: `support@photuesoftware.com`
- Security reports: `report@photuesoftware.com`

## License

Commercial proprietary license, copyright © 2026 Pho Tue SoftWare And Technology Solutions Joint Stock Company. See [`LICENSE`](LICENSE), [`COMMERCIAL-LICENSE.md`](COMMERCIAL-LICENSE.md), and [`LEGAL-NOTICE.md`](LEGAL-NOTICE.md).

## Project documents

[License](LICENSE) · [Commercial licence](COMMERCIAL-LICENSE.md) · [Notices](NOTICE) · [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md) · [Changelog](CHANGELOG.md)

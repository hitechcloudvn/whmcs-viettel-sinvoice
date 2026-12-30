<p align="center"><img src="images/banner-en.png" alt="Viettel SInvoice for WHMCS"></p>

# Viettel SInvoice for WHMCS: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

WHMCS addon that issues Vietnamese e-invoices through Viettel SInvoice when a bill is paid.

Download: [PowerPoint](whmcs-viettel-sinvoice-en.pptx) · [PDF](whmcs-viettel-sinvoice-en.pdf)

## Billing twice

| Before | With this project |
| --- | --- |
| Accounting types paid bills into Viettel again | Paid WHMCS invoices are issued automatically |
| After a timeout nobody knows if it was issued | The stored UUID is used to ask Viettel |
| A second attempt could issue twice | Status is tracked for every invoice before a retry |

## What it does

<img src="images/features-en.png" alt="Automatic issue; By hand; Reconcile; Three sign-in modes; Careful transport; Two languages">

## From payment to e-invoice

<img src="images/flow-en.png" alt="Paid → Send → Record → Reconcile">

## In the repository

| Part | What it does |
| --- | --- |
| viettel_sinvoice.php | Addon: settings, admin page, activation |
| hooks.php | InvoicePaid and DailyCronJob |
| lib/ | Viettel client, invoice data and storage |
| lang/ | English and Vietnamese texts |
| docs/ | Installation and configuration guides |

## Set it up

1. Get API credentials, template and series from Viettel
2. Install the release and activate the addon
3. Fill in seller details, VAT and buyer tax-code rules
4. Issue one test invoice before you turn on automatic issue

```bash
# release package, unpacked in the WHMCS root
cp -r viettel_sinvoice <whmcs>/modules/addons/

# WHMCS admin: activate Viettel SInvoice, then fill in
#   sign-in: API key, Basic Auth or token cookie
#   seller details, template and series, default VAT

# pay a test invoice in VND, then open the addon page
```

## Restrictions

- **VND only.** Invoices in another currency are not issued
- **Your data, your duty.** Check tax rates and buyer details, the addon does not advise on tax
- **Commercial licence.** Proprietary software, use needs a licence from the owner

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](whmcs-viettel-sinvoice-en.pdf)

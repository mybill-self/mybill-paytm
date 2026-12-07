# Paytm integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `paytm`
- Class: `Modules\PaymentGateways\Paytm\PaytmGateway`
- Installed path: `modules/payment-gateways/paytm/PaytmGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `mid` (text), required — Merchant ID (MID)
- `merchant_key` (password), required — Merchant Key. The 16 character key from your Paytm dashboard. It signs and verifies every request.
- `website` (text), required — Website name. DEFAULT for production, WEBSTAGING when testing.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.

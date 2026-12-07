# Paytm for MyBill

Paytm wallet, UPI, cards and net banking for Indian customers. Every payment is confirmed with a signed order status call before an invoice is marked paid.

This is the official Paytm payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- Paytm website: https://business.paytm.com
- Paytm API documentation: https://business.paytm.com/docs/api/

## What it does

- Signed webhook notifications

## Supported currencies

INR

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Paytm** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Paytm credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Merchant ID (MID) | text | Yes |
| Merchant Key | password | Yes |
| Website name | text | Yes |

- **Merchant Key** — The 16 character key from your Paytm dashboard. It signs and verifies every request.
- **Website name** — DEFAULT for production, WEBSTAGING when testing.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-paytm/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.

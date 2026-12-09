# OVHcloud Europe integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: infrastructure provider
- Slug: `ovh_eu`
- Class: `Modules\Providers\OvhEu\OvhEuProvider`
- Installed path: `modules/providers/ovh_eu/OvhEuProvider.php`

## Settings

- `application_key` (text), required — Application Key. Shown on the OVHcloud token page after you create the keys.
- `application_secret` (password), required — Application Secret. Shown only once. Stored encrypted.
- `consumer_key` (password), required — Consumer Key. Stored encrypted. Leave as-is to keep the saved value.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.

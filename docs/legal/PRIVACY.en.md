# Animavyr Privacy Policy

Last updated: 2026-12-08

## 1. Scope and Contact

This policy explains how the Taiwan-based operator providing Animavyr under the individual trading name Niaudio ("we", "us", or "our") handles data relating to the website, App, license purchases, and support. For privacy or personal-data questions, contact support@animavyr.com.

Animavyr is designed to keep creative data locally. Licensing, updates, payments, support, and third-party tools you configure may require network processing. This policy does not replace the privacy policies of third-party services.

## 2. Projects and Local Data

Stories, assets, workflows, and outputs are stored by default in the local workspace you choose. The App also stores settings, recent-use records, folder permissions, license state, and the version, time, and checkbox results of third-party tool use confirmations on your device.

Using the App does not automatically upload your projects or assets to our servers. You manage, back up, and delete local data yourself.

## 3. Licensing and Updates

When activating, revalidating, or deactivating a paid license, the App sends a license key or license identifier, a randomly generated installation identifier, license type, and necessary verification data to our licensing service. Our authorized payment platform (merchant of record) issues license keys for licenses sold through its platform. Activating a paid license key requires a version of the App that supports it. The licensing service (Cloudflare Workers and Cloudflare D1) receives the license key and randomly generated installation identifier, and stores only irreversible salted hashes of the key and installation identifier, along with license tier, activation/deactivation timestamps, and license status; it does not store buyer names, email addresses, or payment details. The installation identifier is randomly generated and 【does not contain hardware fingerprints and is not used to track usage behavior】. This data provides licensing, manages activated devices, and prevents abuse; it does not include your stories or creative assets. Without the necessary data, paid-license activation cannot be completed.

GitHub provides App updates and installer downloads. When checking for or downloading them, GitHub and network providers may process IP addresses, request times, and device/software technical information under their privacy policies.

## 4. Third-Party Tools You Connect

Animavyr does not include or host any model. Running LM Studio, ComfyUI, or custom workflows sends prompts, story excerpts, reference assets, workflow parameters, and task information to endpoints configured by you or specified by the workflow.

- An endpoint on your computer: data between the App and that local endpoint does not pass through Animavyr's servers. If the workflow or its nodes call external services, data may still leave your device.
- An endpoint in an external cloud: the service processes the data under its own retention, usage, and security practices.

Check asset licenses, confidentiality requirements, and endpoint privacy policies before submitting data. A third-party tool use confirmation only indicates that you have read the notice; it does not constitute consent to any personal-data processing.

## 5. Payments, Website, and Support

Our authorized payment platform acts as the merchant of record for Animavyr licenses purchased through its platform. It processes payments and orders and issues license keys, and may handle checkout contact information, order details, payment data, and license keys. Cloudflare hosts the website.

When you contact support, we process your contact email, description, and any order, version, or error information you choose to provide. Mail to support@animavyr.com is forwarded through Cloudflare to Google Gmail. The website form sends mail through Resend and uses short-lived abuse-prevention identifiers and counters. Do not submit passwords, complete license keys, or unnecessary private creative content.

Support content is used only to respond, resolve issues, and handle necessary transactions, not for marketing without permission.

### Service Providers

| Provider | Purpose | Data Potentially Processed |
| --- | --- | --- |
| Authorized payment platform (Merchant of Record) | Merchant of record, payment and order processing, license key issuance | Checkout contact information, order and payment data, license keys |
| GitHub | Updates and downloads | IP addresses, request times, technical information |
| Cloudflare | Website delivery, license verification and seat management (Workers / D1), security, and email forwarding | Network connection data, salted license-key and installation-identifier hashes, license status, forwarded mail |
| Google Gmail | Receiving support email | The email content you send |
| Resend | Sending website form submissions | Form content, contact email |

### Cross-Border Processing

These providers process data under their own privacy policies. Data may be processed outside Taiwan, including in the United States.

## 6. Website Storage, Analytics, and Telemetry

The website stores language and appearance preferences in your browser. Cloudflare Web Analytics is not currently enabled. Cloudflare and other infrastructure providers may still process network data needed to deliver, secure, and protect the website from abuse.

The App does not send usage analytics, automatic crash reports, or advertising-tracking data by default. If optional analytics, marketing, or other data uses are introduced, we will provide notice first and consent or opt-out choices where required by law.

## 7. Data Uses, Retention, and Your Rights

| Data | Main Purpose | Retention Period |
| --- | --- | --- |
| License and transaction records | Providing licensing, meeting legal obligations, and resolving disputes | As needed to provide licensing, meet legal obligations, and resolve disputes |
| Salted license hashes and activation seat records | Verifying licenses, managing single-device activation seats, and handling deactivation, refund, or dispute status | Retained for the active license period and any necessary dispute-handling period; deactivated seat records may be periodically purged or de-identified according to operational needs |
| Support records | Responding and resolving issues | 12 months after resolution, then deletion or de-identification, except where continued retention is necessary for legal, transaction, or dispute purposes |
| Abuse-prevention identifiers and counters | Preventing abuse | Expire according to their purpose; current website-form rate-limit records last approximately 10 minutes |

Third-party logs and backups follow their providers' retention rules.

Under Taiwan's Personal Data Protection Act, contact support@animavyr.com to request access to, copies of, correction of, restriction of processing of, or deletion of personal data we hold. We will use the minimum necessary identity verification and respond within the applicable legal time limits. Deleting local data does not automatically delete data already sent to third-party endpoints or services. We handle third-party-held data to the extent we control it or can assist.

## 8. Security, Minors, and Policy Updates

We take reasonable measures to protect data we handle, but no device or network can be guaranteed completely secure. Protect your device, licenses, and backups. If a data breach may affect you, we will provide notice as required by law. Use by minors must comply with local law and guardian-consent requirements.

Policy versions are identified by the displayed date. Material changes will be notified through the website, App, or GitHub Release notes, with consent obtained where required by law. The website provides the current version, and the App includes a copy for offline reading.

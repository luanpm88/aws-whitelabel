# AWS Whitelabel for Acelle Mail

Hide **Amazon SES** from your customers. When a customer verifies a DKIM sending domain, this plugin rewrites the DKIM CNAME values from `*.dkim.amazonses.com` to `*.dkim.{your-brand}` and quietly provisions the matching proxy records in **your** Route53 hosted zone — so the DNS your customers copy carries your brand, never AWS. Two screens to set up, then it runs itself on every new domain.

## Why AWS Whitelabel

- **No amazonses string, ever** — customer-facing DKIM CNAMEs read `*.dkim.{your-brand}` instead of `*.dkim.amazonses.com`. SPF and identity records pass through unchanged, so nothing else breaks.
- **Fully automatic Route53 UPSERT** — the moment SES issues DKIM tokens for a customer domain, the proxy CNAME chain is written into your Route53 zone. It runs as an async queued job, so the customer request never blocks on AWS.
- **Two-step setup wizard** — paste your IAM access key + secret (validated live against Route53 on save), then pick a brand hosted zone from a dropdown auto-populated from your AWS account. No config files, no CLI.
- **Built-in NS-delegation health check** — warns you if the chosen brand domain is not delegated to Route53, catching the one mistake that would make the proxy CNAMEs invisible and silently fail every DKIM verification.
- **Automatic orphan cleanup** — proxy CNAMEs are deleted when a customer removes a sending domain, when you switch brand zones, or when the plugin is uninstalled. No stale records left behind.
- **Contextual status chips + modals** — Amazon SES sending-server edit pages and the customer DNS-records page show a *Whitelabelled · brand* / *Not whitelabelled* chip with a modal explaining the brand-domain proxy.

## Requirements

- Acelle Mail **4.2.0-p68+**
- An **AWS account** with your brand domain in a **Route53 hosted zone** (registrar NS delegated to Route53)
- An **IAM access key** with Route53 `ListHostedZones`, `GetHostedZone`, `ListResourceRecordSets`, `ChangeResourceRecordSets`
- At least one **Amazon SES sending server** (`amazon-api` or `amazon-smtp`)
- A **running queue worker** for the async CNAME jobs

## Install

The plugin ships pre-installed. Confirm it under **Admin → Plugins** — you'll find **AWS Whitelabel** in the installed list.

![AWS Whitelabel in the installed plugins list](images/01-plugins.png)

## Configure

Open the plugin's settings from **Admin → Plugins** — locate **AWS Whitelabel** and click its **Settings** (gear) button. The wizard routes you to the right step automatically: no credentials → Step 1, credentials but no zone → Step 2, both saved → summary card.

**1. Step 1 — Configure AWS credentials.** Enter the two fields, then click **Save & Connect** (the credentials are tested live against Route53 before they're stored):

- **AWS Access Key ID** — the key for an IAM user that carries the four Route53 permissions above (placeholder `AKIA…`).
- **AWS Secret Access Key** — the matching secret. It's stored write-only; re-submit to replace it later.

The right-hand **Setup checklist** panel walks you through creating the brand domain, the Route53 hosted zone, the NS delegation, and the IAM user — and gives you a copy-paste IAM policy scoped to exactly those four Route53 actions (the plugin never touches IAM, S3, EC2, or any other service).

**2. Step 2 — Choose brand domain.** Pick your **Brand domain (Route53 hosted zone)** from the dropdown — it's populated by a live Route53 `ListHostedZones` call, so only real zones in your account appear. Click **Save & Activate**. If the domain isn't delegated to Route53, an inline **NS-delegation warning** shows the Route53-authoritative NS records next to what public DNS actually resolves, so you can fix the registrar before relying on the whitelabel.

**3. Done.** With both saved, the settings page shows a summary card with **Test Connection**, **Edit Credentials**, **Change Brand Domain**, and **Disconnect**.

## Usage

There's nothing to run per campaign. Once activated, every time one of your customers verifies a DKIM domain on an Amazon SES sending server, the plugin rewrites the CNAME values they see to `*.dkim.{your-brand}` and UPSERTs the matching proxy records into your Route53 zone in the background. The DNS chain resolves in three hops — customer DNS → your brand zone → amazonses.com — with no AWS string visible on the customer side. On SES sending-server edit pages and the customer DNS-records page, a status chip confirms whether the domain is whitelabelled.

> **Tip.** Use a **subdomain** as your brand zone (e.g. `mail.yourbrand.com`) rather than your apex domain — it keeps the proxy CNAMEs isolated from your main site's DNS, and switching it later only touches records you control.

## Troubleshooting

- **"No hosted zones found"** on Step 2 — the credentials are valid but for the wrong AWS account, or the IAM user lacks `ListHostedZones`. Re-check the key under **Edit Credentials**.
- **NS-delegation warning won't clear** — the brand domain's registrar NS records don't yet point at Route53. Update the registrar to the four NS values from Route53's DelegationSet; the proxy CNAMEs are invisible to public resolvers until this is fixed, and DKIM verification will silently fail.
- **Customer DKIM stays `amazonses.com`** — the rewrite only applies to Amazon SES sending servers (`amazon-api` / `amazon-smtp`). Confirm the domain belongs to an SES server and that the plugin shows *Whitelabelled · brand*.
- **CNAMEs never appear in Route53** — the UPSERT runs as a queued job. Make sure a **queue worker** is running, then re-verify the domain.

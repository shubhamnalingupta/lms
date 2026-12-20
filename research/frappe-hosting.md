# Frappe Cloud or self-hosted for the client sites? (issue #17)

Researched 2026-12-20. Setup assumed: one Frappe site per client, Frappe LMS (unmodified, pinned to release tags) plus our one private custom app. Learners use the LMS web UI on the client's domain (e.g. `learn.techiegigs.com`). The mobile apps are Expo webview wrappers. We start with TechieGigs (India, a few thousand learners) plus a few resale clients, run by a small team.

**Recommendation for v1: Frappe Cloud, on a private bench group (our own "bench") in the Mumbai region.** Start with per-site plans. Move the bench group to a dedicated server once the per-site bills add up to more than a server costs (probably around 3 to 6 sites; check the live prices). Keep self-hosting as a later option for cost. The code is the same either way, so switching later means moving sites, not rewriting anything.

## How this was researched, and what could not be checked

- `frappe.io`, `frappecloud.com` and `docs.frappe.io` are blocked in this research session's network. **I could not read the live pricing page or the Frappe Cloud docs directly.**
- The primary sources are the GitHub code that runs Frappe Cloud (`frappe/press`, commit `bd550e2`), the framework (`frappe/frappe` `version-16`, commit `ecba56a`) and `frappe/bench` (commit `8b7bd1d`).
- Prices come from a pricing fixture in `frappe/press`, plus search-engine snippets of official frappe.io pages. Both are marked below. **Check every price on https://frappe.io/cloud/pricing before committing.**
- "UNVERIFIED" means I did not confirm it in a primary source.

## Summary table

| # | Topic | Frappe Cloud | Self-hosted bench (VM in India) |
|---|---|---|---|
| 1 | Many sites per bench, custom domain and SSL per client | Yes. Each site can have custom domains, and Frappe Cloud issues and renews TLS automatically. | Yes. Use `bench setup add-domain` and `bench setup lets-encrypt`; bench installs a certbot renew cron. A DNS-multitenant nginx setup is needed. |
| 2 | Custom app from a private GitHub repo | Yes, through the Frappe Cloud GitHub App installed on our org. Needs a **private bench**, which the cheapest site plan does not include. | Yes. `bench get-app git@github.com:org/app.git` with an SSH deploy key. |
| 3 | Pin versions, staging, rollout, rollback | Each deploy picks an exact commit per app. Sites move to the new bench one by one. A failed update recovers automatically. **Picking an older release (downgrade) is not supported.** | Full control (`bench switch-to-branch`, git checkout of a tag). Rollout, staging and rollback are all scripts we write and maintain. |
| 4 | Push notification relay | Not needed for v1 (see section 4). | Same. |
| 5 | Backups, India region | Scheduled backups; offsite backups on plans from $25 up. A Mumbai cluster exists. | `bench backup` / scheduler backups. Offsite copies and restore drills are on us. Any India cloud region works. |
| 6 | Cost per client site | About $25 (₹2,050) per site per month at the smallest plan that allows a custom app (fixture data, UNVERIFIED live). A dedicated server costs from about ₹6,000 / $75 a month (UNVERIFIED). | VM cost plus our time. Cheapest in cash, most expensive in hours. |
| 7 | Ops effort | Low: OS, MariaDB, TLS, backups and monitoring are run for us. | High for a small team: OS patches, MariaDB, Redis, nginx, certbot, backups, monitoring, on-call. |

## 1. Many sites per bench, custom domains and SSL

**Frappe Cloud**
- Sites live on a "Release Group" (shown as a bench group in the dashboard). Many sites can share one release group, and each site has its own plan (`press/press/doctype/release_group/release_group.json`, `press/fixtures/site_plan.json`).
- Custom domains: the `Site Domain` doctype supports `A`, `NS` and `CNAME` DNS types. It creates a TLS certificate per domain and adds the host to the proxy (`press/press/doctype/site_domain/site_domain.py`: `create_tls_certificate`, `process_new_host_job_update`). Certificates are handled in `press/press/doctype/tls_certificate/tls_certificate.py`.
- White-label means: the client adds a CNAME (or A record) for `learn.client.com`, and Frappe Cloud issues the certificate. The default `*.frappe.cloud` hostname still exists alongside it.

**Self-hosted**
- bench supports many sites per bench natively. `bench/config/lets_encrypt.py` runs certbot per site or custom domain and installs a root cron job: `certbot renew -a nginx --post-hook "systemctl reload nginx"`.
- We would own DNS-multitenant nginx config, certificate failures and renewals.

## 2. Installing our private custom app

**Frappe Cloud**
- An app source stores `repository_owner`, `repository`, `branch` and a `github_installation_id` (`press/press/doctype/app_source/app_source.json`). Private repos are reached through the Frappe Cloud GitHub App's installation token (`press/press/doctype/github_installation/github_installation.py`, `get_access_token`).
- If the app is removed from GitHub, the source is marked `uninstalled` and new releases stop working (from the field description).
- **Plan gate:** in the press fixture, the `USD 10` site plan has `private_benches = 0`. Plans from `USD 25` up have `private_benches = 1`. A custom app needs a private bench, so the floor per site is the $25 tier. A web snippet of the Frappe Cloud pricing doc agrees: private bench plans "start from $25 / ₹2,050 per month on AWS and OCI" (UNVERIFIED live).

**Self-hosted**
- `bench get-app` accepts `git@github.com:org/repo.git` (SSH) and `--branch` (`bench/app.py`, `bench/commands/make.py`). We need to manage an SSH deploy key on the server.

## 3. Pinning versions, staging, controlled rollouts, rollback

**Frappe Cloud** (`press/api/bench.py`)
- App sources track a **branch**. Every commit becomes an `App Release` (identified by its `hash`). A deploy requires an explicitly selected release (commit) for every app: `validate_app_hashes` throws "Every app needs a selected release…".
- The dashboard looks up the git tag for a deployed hash (`get_app_tag`). So "pin LMS to tag vX.Y.Z" means: track the stable branch and select the release whose hash is that tag. Auto-deploy per app is a per-app checkbox (`enable_auto_deploy`), so we can leave it off.
- **No downgrades:** `search_releases` only returns releases newer than the current one (comment: "downgrading apps is not supported"). Yanked releases cannot be deployed.
- **Controlled rollout:** `deploy_and_update(name, apps, sites=…)` builds a new bench image and updates only the listed sites. That lets us update the staging site first, then clients one by one.
- **Staging:** create a second site (for example `staging.<…>.frappe.cloud`) on the same bench group, or a second bench group. The fixture has a zero-priced `Enterprise Staging` plan, but it looks internal or enterprise-only (UNVERIFIED for us).
- **Rollback:** if a site update fails, press automatically moves the site back to its old bench and restores tables from the pre-update backup (`docs/code/site-update/index.md`). If an update succeeds but is bad, there is no one-click downgrade. The fix is to deploy a forward fix, or restore a backup. Keep app migrations backward-safe.

**Self-hosted**
- Anything is possible: `git checkout <tag>` per app, then `bench migrate` and `bench build`. Rolling back code is easy; rolling back the **database** needs the backup taken before `bench update` (bench takes one by default; `docs/commands_and_usage.md`).
- Per-client staged rollout on one bench is awkward, because all sites on a bench share one code version. Running separate benches (or containers via `frappe/frappe_docker`) for "canary" clients is more for us to build.

## 4. Push notification relay

- Frappe's relay (`frappe/push_notification.py`) is a client for a **central relay server**. Its URL comes from site config `push_relay_server_url`. `Push Notification Settings` refuses to enable without that key (`push_notification_settings.py`). On first use the site registers itself for an API key and secret.
- The settings text says: the relay sends "through Firebase Cloud Messaging. This server only stores user tokens and error logs, and no messages are saved."
- It is **not tied to Frappe Cloud in code**: any site with `push_relay_server_url` set can use it. Whether Frappe's hosted relay accepts self-hosted sites, and at what URL, is UNVERIFIED. Community self-hostable relays exist (for example `metalmon/notification-relay`, "Push Notification Relay Server for Frappe Apps"; not official).
- **It does not help us in v1:**
  - (a) Frappe LMS does not use it. A code search of `frappe/lms` finds no `push_notification` or `PushNotification` hits; the users of it are apps like `frappe/hrms` and `frappe/raven`.
  - (b) The client side is **web push through FCM in a service worker** (`hrms/frontend/public/frappe-push-notification.js`). That generally does not work inside an Expo/React Native WebView (UNVERIFIED here; WebViews do not run the Push API the way browsers do).
- Mobile push should come from our custom app calling Expo's push service with native tokens registered by the wrapper. That works the same on either hosting choice.

## 5. Backups, India region, latency

**Frappe Cloud**
- Sites have scheduled logical (and physical) backup times, plus an offsite toggle where the plan allows it (`press/press/doctype/site/site.py`: `logical_backup_times`, `skip_offsite_backups`, `offsite_backups_available`).
- In the fixture, `USD 10` has `offsite_backups = 0`, and `USD 25` and up have `1`. Backup retention counts are not in what I read (UNVERIFIED).
- **India:** `Mumbai` is a cluster in press code (`press/utils/__init__.py` cluster coordinates; dashboard region lists in `dashboard/src/objects/common/index.ts`; `fc deploy --cluster` example "Mumbai"). Hosting in Mumbai keeps latency low for Indian learners.

**Self-hosted**
- `bench backup` (with `--with-files`) and the scheduler's automatic backups. Offsite copies (S3 or similar), encryption, retention and restore tests are all ours to build.
- Any India region works (for example AWS Mumbai `ap-south-1`); latency is about the same as Frappe Cloud Mumbai.

## 6. Pricing and rough monthly cost per client site

Source A is the site-plan fixture in `frappe/press` (`press/fixtures/site_plan.json`, last modified 2026-05-22). This is seed data in the repo and **may differ from live prices**. CPU is hours per day; disk and database are in MB.

| Fixture plan | INR/mo | USD/mo | CPU h/day | Disk | DB | Private bench (custom app) | Offsite backups |
|---|---|---|---|---|---|---|---|
| USD 10 | 820 | 10 | 1 | 5,120 | 500 | no | no |
| USD 25 | 2,050 | 25 | 2 | 25,600 | 1,024 | yes | yes |
| USD 37.5 | 3,075 | 37.5 | 3 | 38,400 | 1,536 | yes | yes |
| USD 50 | 4,100 | 50 | 4 | 51,200 | 2,048 | yes | yes (+support) |
| USD 100 | 8,200 | 100 | 8 | 102,400 | 4,096 | yes | yes (+support) |

The fixture also has "- Hetzner" variants of these plans with more CPU for the same price. Hetzner is not in India, so they are not relevant for us.

Source B is search-engine snippets of official frappe.io pages. These are **UNVERIFIED**, because I could not open the pages.
- The cheapest site plan is shown as $5. A Frappe blog post says the $5 plan closed to new customers on 1 Dec 2026, and existing subscribers keep it.
- Private bench "from $25 / ₹2,050 per month on AWS and OCI", which matches the fixture.
- Dedicated hosting (frappe.io/cloud/dedicated-hosting): lowest tier "₹6,000 / $75 /mo, 2 vCPU, 8 GB, 100 GB". Servers page entries tagged Mumbai include prices up to "₹64,000 / mo (8 vCPU, 64 GB)". Which specs go with which price was unclear in the snippets.
- A forum reply says sites on a dedicated server are not billed separately; you pay only for the server (UNVERIFIED).

**Rough v1 cost on Frappe Cloud (to be checked against live prices):**
- Shared servers, private bench: about $25 (₹2,050) per client site per month at the smallest plan. TechieGigs with a few thousand learners may need $50 to $100 (₹4,100 to ₹8,200) for CPU headroom. That gives roughly TechieGigs plus 4 small clients ≈ $50 + 4 × $25 = **about $150 (₹12,300) a month**.
- Dedicated server, Mumbai: from about ₹6,000 / $75 a month for the whole server (UNVERIFIED). Past about 3 to 4 sites this is likely cheaper per site, but we would need to size it (whether the app and database run on separate servers is UNVERIFIED).

**Self-hosted:** VM, disk, snapshots and object storage for backups in an India region, plus engineer time. I did not collect VM prices (not a Frappe primary source); get them from the cloud provider's calculator. Cash cost will be lower than Frappe Cloud. Engineer time (section 7) is the real cost.

## 7. Ops effort for a small team

- **Frappe Cloud:** we press "Deploy" for new releases, choose which sites to update, and watch the dashboard. Frappe runs OS and MariaDB patching, TLS, backups, server monitoring and failed-update recovery (`docs/code/site-update/index.md`). The remaining risk is tied to their platform: they can change prices (as the $5 plan closure shows), downgrades are not possible, and we have less low-level control.
- **Self-hosted:** we own OS security patches, MariaDB, Redis, nginx, supervisor, certbot renewals, offsite backups and restore drills, uptime and disk monitoring, the Python/Node toolchain for `bench update`, and being on call. The official container route (`frappe/frappe_docker`, "production-ready Docker images and Compose setups") reduces snowflake servers but adds Docker know-how.

## Recommendation

**Use Frappe Cloud for v1.**
1. Create one private bench group in **Mumbai** with Frappe LMS (stable branch, deploy releases whose hash matches the chosen tag) and our custom app (connected through the GitHub App, auto-deploy **off**).
2. Put a `staging` site on the same bench group. Every deploy updates staging first, then client sites through the selective site update.
3. Give each client one site with their CNAME domain; Frappe Cloud handles TLS.
4. Start on the $25 plan (or higher for TechieGigs). Look at a dedicated Mumbai server when there are about 4 or more sites, or when CPU limits bite.
5. Ship mobile push through our custom app and Expo push, not the Frappe relay.
6. Write app migrations so a bad release can be fixed by deploying forward, because Frappe Cloud cannot downgrade.

**Re-check self-hosting when:** the per-site bill becomes significant, we have someone who owns ops, or a client needs data in their own cloud account.

## Open items to verify (need frappe.io / docs.frappe.io access)
- Live site, private-bench and dedicated-server prices in INR for the Mumbai region, and whether GST is added on top.
- Backup retention per plan, and whether staging sites are discounted.
- Whether Frappe LMS is offered as a marketplace app with a stable-branch source on Frappe Cloud.
- Whether Frappe's hosted push relay serves self-hosted sites (only matters if we ever use web push).

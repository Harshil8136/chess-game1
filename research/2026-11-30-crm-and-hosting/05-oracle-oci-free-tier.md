# Oracle Cloud (OCI) Always Free: a new server?

[Back to the index](README.md)

**Short answer: a second free Arm server is not available for free.** Oracle allows one free account per person, and that account's free Arm compute is a single pool of 2 OCPUs and 12 GB, which the current server already uses. The realistic options are below.

> [!WARNING]
> Oracle's free tier shrank. The Arm allowance is now **1,500 OCPU-hours and 9,000 GB-hours a month, which Oracle says equals 2 OCPUs and 12 GB** for Always Free tenancies. Many guides online still say 4 OCPUs and 24 GB; that is out of date.

## What Always Free includes today

| Resource | Allowance | Notes |
| --- | --- | --- |
| Arm compute (`VM.Standard.A1.Flex`) | 2 OCPUs and 12 GB total | One server with all of it, or two with 1 OCPU each |
| AMD micro servers (`VM.Standard.E2.1.Micro`) | Up to 2 | 1/8 OCPU and 1 GB each; fine for a tiny tool, not for an app |
| Block storage | 200 GB total | Each boot disk is at least 47 GB |
| Region | Your home region only | Chosen at sign-up, can't be changed |
| Account | One free account per person | "Creating or attempting to create multiple free accounts is prohibited" |
| Card | A credit card is required to sign up | Prepaid and virtual cards are refused |

Sources: [Oracle Always Free resources](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm), [Oracle Cloud Free Tier FAQ](https://www.oracle.com/cloud/free/).

## The rules that can take a free server away

| Rule | What it says | How to stay safe |
| --- | --- | --- |
| Idle servers | Oracle may reclaim a free server if, over 7 days, 95th-percentile CPU is under 20%, network under 20% and (on Arm) memory under 20% | Real apps usually keep memory above 20%; watch it |
| Idle accounts | An account left idle 30 days or more may be suspended or terminated | Sign in and use it regularly |
| Capacity | "Out of host capacity" errors are common in busy regions | Try another availability domain, or upgrade to Pay As You Go |
| Multiple accounts | A second free account for the same person breaks the terms | Don't make one |

> [!TIP]
> **Upgrading the account to Pay As You Go** keeps everything that is free still free, fixes most capacity errors and gives access to support. Oracle only bills for use above the Always Free amounts. Set a budget alert at $1 so nothing is charged by surprise.

## Options for "a new server"

| Option | Cost | Allowed? | Good for | Verdict |
| --- | --- | --- | --- | --- |
| Split the current free pool (two 1 OCPU / 6 GB servers) | $0 | Yes | Separating production from trials | Halves the current server; not worth it |
| Add the two free AMD micro servers | $0 | Yes | A tiny monitor or relay | Too small for a CRM |
| Same account on Pay As You Go, extra Arm capacity above the free pool | Paid per OCPU-hour and GB-hour (check Oracle's price list) | Yes | A second real server | **Best if you need more capacity** |
| A second free account in your name | $0 | **No** (against the terms) | n/a | Don't |
| The client opens its own Oracle account | $0 for the client | Yes, it is their account | A client's own Twenty, isolated from yours | **Best for a client that wants its own server** |
| A small paid VPS elsewhere (for example Hetzner or DigitalOcean) | A few dollars a month (check current prices) | Yes | A second region, a standby | Good backup or staging option |

## Recommendation

1. **Keep Twenty on the current server.** Once the CRM trial ends and the three CRMs not chosen are removed, it has room (see [04](04-hosting-compared.md#hosting-the-whole-thing-on-a-vps)).
2. **If a client wants its own server,** let the client open its own Oracle account. You set it up behind its own Cloudflare Tunnel, using the same app-group setup. That account is theirs, which also fits Oltrem's one-account-per-client idea.
3. **If you need more room yourself,** move your Oracle account to Pay As You Go with a budget alert, rather than opening a second free account.

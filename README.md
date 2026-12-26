# Awesome Free CI/CD

Free CI/CD you can use with a **personal GitHub account**, with the free-tier limits checked on each provider's official pricing or docs pages.

> **Last verified: December 2026** (December 26, 2026). Free tiers change often. Check the linked pricing page before you rely on a number.

## Quick picks for personal private repos

| If you want... | Use | Why |
| --- | --- | --- |
| Zero setup | **GitHub Actions** | Built in. $12/month of compute, about 2,000 Linux minutes. |
| The most free Linux minutes | **CircleCI Free** | 30,000 credits/month, about 6,000 min on Docker Small. No card. |
| A second pool on top of Actions | **Semaphore** or **Buildkite Free** | $15 credits (about 2,000 Linux min) or 2,000 Linux vCPU-min per month. |
| Free macOS for mobile apps | **Bitrise Hobby** or **Codemagic** | 500 min (Linux or macOS) or 250 macOS M2 min per month. |
| Keep your `.github/workflows`, free runners | **Ubicloud** or **InstaBox CI** | Drop-in `runs-on` runners. Ubicloud: $2.50/month credit (about 1,250 min), card required. InstaBox: Free plan, card required. |
| More free Linux minutes from the clouds | **Google Cloud Build** or **AWS CodeBuild** | 2,500 min or 100 min per month. Both need a cloud billing account. |
| Your own hardware | **GitHub Actions self-hosted** | Self-hosted runner minutes are free. |
| Deploy a site on push | **Cloudflare Workers Builds / Pages** | 3,000 build min or 500 builds per month. |

## Comparison

**GHA `runs-on`?** says whether the service can run your existing `.github/workflows` jobs as a GitHub Actions runner by changing the `runs-on` label. "No" means it uses its own pipeline config.

| Provider | Private repos? | Public repos? | Free monthly quota | Concurrency | Runner OS | Credit card? | GHA `runs-on`? | Pricing |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| GitHub Actions | Yes | Yes, unlimited | $12 compute (about 2,000 Linux min) | 20 jobs (5 macOS) | Linux, Windows, macOS | No (needed only to go past quota) | Yes (native) | [link](https://docs.github.com/en/billing/concepts/product-billing/github-actions) |
| InstaBox CI | Yes | Yes | Free plan: 1 machine (4 vCPU / 8 GiB), 100 job starts/UTC day; monthly free hours not published | 1 machine at a time | Linux (Ubuntu 24.04); macOS paid | Yes, card on file required | Yes (drop-in runner) | [link](https://instabox.sh/docs/use-cases/ci) |
| Ubicloud runners | Yes | Yes | $2.50 credit (about 1,250 min on 2 vCPU) | Not stated | Linux x64, arm64 | Yes, required | Yes (drop-in runner) | [link](https://www.ubicloud.com/docs/about/pricing) |
| Google Cloud Build | Yes | Yes | 2,500 min on e2-standard-2 | Not stated | Linux | GCP billing account required | No (own YAML) | [link](https://cloud.google.com/build/pricing) |
| AWS CodeBuild | Yes | Yes | 100 min (general1.small / arm1.small) or 6,000 Lambda build seconds | Not stated | Linux x86, Arm | AWS account required | Yes (drop-in runner) | [link](https://aws.amazon.com/codebuild/pricing/) |
| CircleCI | Yes | Yes, plus OSS credits | 30,000 credits (about 6,000 Docker Small min) | 30 (1 macOS) | Linux x86/Arm, Windows, macOS | No | No (own YAML) | [link](https://circleci.com/pricing/) |
| Azure Pipelines | Yes | Public projects retired | 1,800 min, 1 job | 1 | Linux, Windows, macOS | Azure subscription link; free grant may need a request | No (own YAML) | [link](https://azure.microsoft.com/en-us/pricing/details/devops/azure-devops-services/) |
| Buildkite Free | Yes | Yes | 2,000 Linux vCPU-min | 10 jobs | Linux AMD64 (Small) | No | No (own YAML) | [link](https://buildkite.com/pricing) |
| Semaphore | Yes | Yes | $15 credits (about 2,000 Linux x64 min) | 20 jobs | Linux x64/ARM, macOS | Not stated | No (own YAML) | [link](https://semaphore.io/pricing) |
| Harness CI | Yes | Yes | 1,000 HSUs; 2,000 cloud credits | 2 Linux, 1 Windows, 1 macOS | Linux, Windows, macOS | No | No (own YAML) | [link](https://www.harness.io/pricing) |
| AppVeyor | No (paid from $29/mo) | Yes, OSS | Unlimited for public projects | 1 | Windows, Linux, macOS | No | No (own YAML) | [link](https://www.appveyor.com/pricing/) |
| Codemagic | Yes | Yes | 250 macOS M2 min | 1 | macOS (free minutes) | No | No (own YAML) | [link](https://codemagic.io/pricing) |
| Bitrise Hobby | Yes, 1 private app | Yes, unlimited | 500 min | Not stated | Linux, macOS | Yes, $0 verification | No (own YAML) | [link](https://bitrise.io/hobby-plan) |
| Expo EAS | Yes | Yes | 15 Android + 15 iOS builds; 60 CI/CD Workflow min | 5 (1 macOS) | Android, iOS | No | No (own config) | [link](https://expo.dev/pricing) |
| Appcircle | Yes | Yes | 20 builds, 30 min max each | 1 | Mobile build machines | Not stated | No (own config) | [link](https://appcircle.io/pricing) |

## General-purpose CI/CD

### GitHub Actions
- **Free plan:** $12/month of included compute for private repos. Public repos run standard runners free with no minute cap.
- **Rates:** Linux 2-core x64 $0.006/min, Linux Arm64 $0.005, Linux 1-core $0.002, Windows $0.010, macOS $0.062.
- **What $12 buys:** about 2,000 Linux x64 min, 2,400 Linux Arm min, 1,200 Windows min, or about 193 macOS min. macOS costs about 10x Linux.
- **Concurrency:** 20 jobs, max 5 macOS. Job timeout 6 hours.
- **Storage:** 500 MB artifacts (shared with Packages), 10 GB cache per repo.
- **GitHub Pro** raises included compute to $18 and concurrency to 40.
- **Gotcha:** with no payment method on file, jobs stop when the $12 runs out. Nothing is charged.
- **Self-hosted runners:** free (see below). The planned self-hosted platform fee was postponed in December 2025.

### InstaBox CI (GitHub Actions runners)
- **Free plan:** $0. Runs `instabox-medium` only: 4 vCPU, 8 GiB, fresh Ubuntu 24.04 machine per job, deleted when the job ends. macOS labels need a paid plan.
- **Limits:** 1 machine, 1 running at a time. Job starts are capped at 3/minute, 50/hour and 100 per UTC day. Past the minute or hour, a job waits; past the day, it is refused and must be re-run.
- **Monthly hours:** the docs say the free machine has a monthly hours allowance, but don't publish the number.
- **Card:** required. The errors docs say a free workspace with no card on file cannot run machines.
- **Personal accounts:** supported. The GitHub App installs on "your account or organization", and the docs explain that Administration permission is how it runs CI for personal accounts.
- **Drop-in:** change `runs-on` to `instabox-medium`. The App asks for Administration read/write to register each job's runner, and nothing on code, PRs or workflows.
- Free machines can be CPU-throttled when the shared server is busy, and upload speed is capped at 50 Mbit/s.

### Ubicloud (GitHub Actions runners)
- **Free:** $2.50 credit per account per month, about 1,250 minutes on the 2 vCPU runner ($0.00125/min standard).
- **Card:** required before you can create resources.
- **Runners:** Linux x64 and arm64, 2 to 30 vCPU. Premium runners are on by default and cost more per minute, so the credit covers fewer premium minutes.
- **Personal accounts:** the quickstart describes connecting "your GitHub Account" and shows your repositories. No org-only restriction is stated.
- **Drop-in:** change `runs-on: ubuntu-latest` to `ubicloud-standard-2`.
- 30 GB free cache per repo (100 GB with premium runners).

### Google Cloud Build
- **Free:** 2,500 build-minutes/month per billing account, on e2-standard-2 (2 vCPU, 8 GB) in the default pool. Google calls this a promotional free tier, subject to change.
- **Billing:** needs a Google Cloud project with a billing account.
- **Personal accounts:** supported. The Cloud Build GitHub App installs "in your account or in an organization you own".
- **Config:** uses its own `cloudbuild.yaml` or a Dockerfile, not GitHub Actions workflows.

### AWS CodeBuild
- **Free:** 100 build minutes/month on general1.small or arm1.small, or 6,000 build seconds/month on Lambda 1 GB. AWS says this free tier doesn't expire after 12 months.
- **Billing:** needs an AWS account.
- **Personal accounts:** supported. A runner project can point at a single repository, `https://github.com/user-name/repository-name`.
- **Drop-in:** CodeBuild can host self-hosted GitHub Actions runners, so existing workflows run by changing `runs-on`. It can also run its own buildspec builds.

### CircleCI
- **Free plan:** 30,000 credits/month, up to 5 active users, no credit card. Credits expire monthly.
- **Credit rates:** Docker Small (1 CPU) 5/min, Docker Medium (2 CPU) 10/min, Arm Docker Medium 13/min, Linux VM Medium 10/min, Windows Medium 40/min, macOS M4 Pro Medium 200/min.
- **Minutes from 30,000 credits:** about 6,000 on Docker Small, 3,000 on Docker/Linux Medium, 750 on Windows, 150 on macOS.
- **Concurrency:** 30 jobs, 1 macOS. Self-hosted runners: 5 concurrent tasks, not charged per minute.
- **Public OSS repos:** up to 400,000 credits/month for Linux OSS builds, plus 30,000 for macOS OSS builds.
- **Gotcha:** Docker Layer Caching costs 200 credits per job.

### Azure Pipelines
- **Free:** 1 Microsoft-hosted job with 1,800 min/month for private projects, max 60 min per job. Plus 1 self-hosted job with unlimited minutes.
- **Gotcha:** new organizations may not get the Microsoft-hosted free grant automatically. Microsoft's docs say to link an Azure subscription to enable it, and Microsoft Q&A (January 2026) says new orgs may need to submit the free parallel jobs request form, which takes about 4-5 business days.
- **Gotcha:** public projects in Azure DevOps are retired, and existing ones become private in 2027. Plan on the private-project limits.
- Connects to GitHub repos owned by a personal user account or an organization.

### Buildkite (Free plan)
- **Free:** up to 5 users, 10 concurrent jobs, 2,000 Linux AMD64 vCPU-minutes/month on Small hosted agents.
- **Not on Free:** hosted Arm, macOS and Windows agents.
- **Self-hosted:** up to 10 concurrent jobs on your own agents.
- 30-day all-access trial first, no card needed.

### Semaphore
- **Free credits:** $15/month, about 2,000 min on Ubuntu x64 2 vCPU.
- **Rates:** Ubuntu x64 $0.0075/min (2 vCPU), Ubuntu ARM $0.003/min (2 vCPU), macOS $0.09/min, self-hosted $0.0025/min.
- **Concurrency:** 20 jobs by default.
- Artifacts: 100 GB storage and 20 GB egress free per month.

### Harness CI
- **Free plan:** $0, up to 25 users, no credit card, 1,000 Harness Subscription Units (HSUs) per month. Builds cost 60 HSUs per repo built per month, plus build minutes by resource class.
- **Harness Cloud:** CI docs say Free plans get 2,000 cloud credits/month. Linux xsmall multiplier 1, Windows small 4, macOS M4 36.
- **Concurrency on Harness Cloud:** 2 Linux, 1 Windows, 1 macOS. Stage timeout on Free is 30 min.
- **Gotcha:** Harness now bills in HSUs, while the CI docs still describe cloud credits. Check which meter your account shows.

### AppVeyor (public repos only)
- **Free:** unlimited public open-source projects, 1 concurrent job, 5 self-hosted jobs.
- **Private projects:** paid, from $29/month.
- Job timeout 60 min.

## Mobile / macOS CI/CD

### Codemagic
- **Free for individuals:** 250 macOS M2 minutes/month, 1 user, 1 parallel build, unlimited apps.
- Linux and Windows are listed at $0.045/min; the free minutes are macOS M2.
- Build timeout 120 min, 3 GB cache per build.

### Bitrise (Hobby)
- **Free:** 500 build min/month shared across Linux and macOS, 1 private app, unlimited public apps, unlimited team members, 1 free on-prem runner.
- **Card:** a $0 card verification is required to activate.
- Build timeout 90 min. Optional pay-as-you-go after 500 min, capped at $15/month.

### Expo EAS
- **Free:** 15 Android + 15 iOS builds/month on a low-priority queue, plus 60 min of CI/CD Workflows.
- **Concurrency:** 5, up to 1 on macOS. Build timeout 45 min.

### Appcircle (Starter)
- **Always free:** 20 builds/month, 1 concurrent build, 30 min max per build, unlimited apps.
- Also 5 store publishes/month (Google Play, TestFlight, Huawei; App Store publishing is paid).

## CD / auto-deploy on git push

| Provider | Free quota | Concurrency | Notes | Pricing |
| --- | --- | --- | --- | --- |
| Cloudflare Workers Builds | 3,000 build min/month | 1 | 20 min timeout, 2 vCPU | [link](https://developers.cloudflare.com/workers/ci-cd/builds/limits-and-pricing/) |
| Cloudflare Pages | 500 builds/month | 1 | 20 min timeout | [link](https://developers.cloudflare.com/pages/platform/limits/) |
| Vercel Hobby | 100 deployments/day | Not stated | Personal, non-commercial use only | [link](https://vercel.com/docs/plans/hobby) |
| Netlify Free | 300 credits/month, hard limit | 1 | Production deploy = 15 credits (about 20/month if nothing else uses credits) | [link](https://www.netlify.com/pricing/) |
| Render Hobby | 500 build pipeline min/month | Not stated | Static sites free; free web services spin down after 15 min idle | [link](https://render.com/pricing) |

- **Netlify:** deploy previews, branch deploys and failed deploys don't use credits. Private repos owned by a GitHub organization need Pro.
- **Vercel:** Hobby builds use 2 vCPU and 8 GB memory. The terms limit Hobby to personal or non-commercial use.

## Free control planes (bring your own runner)

| Option | What you get free | Notes |
| --- | --- | --- |
| [GitHub Actions self-hosted runners](https://docs.github.com/en/billing/concepts/product-billing/github-actions) | Self-hosted runner usage doesn't count against included compute | You run and secure the machines. Don't use self-hosted runners on public repos that accept outside pull requests. |
| [Buildkite Free](https://buildkite.com/pricing) | Up to 10 concurrent self-hosted jobs, 5 users | Hosted agents also included (2,000 Linux vCPU-min). |
| [Azure Pipelines self-hosted](https://azure.microsoft.com/en-us/pricing/details/devops/azure-devops-services/) | 1 self-hosted parallel job, unlimited minutes | Granted automatically. |
| [CircleCI self-hosted runners](https://circleci.com/pricing/) | 5 concurrent tasks | Not charged per build minute. |
| [Woodpecker CI](https://woodpecker-ci.org/docs/administration/configuration/forges/github) | Open-source CI server you host yourself | Connects to GitHub through an OAuth app. You pay only for your own server. |

## Notes / not included

Checked on December 26, 2026. These don't have an ongoing free tier for a personal GitHub account, or no longer exist:

- **Blacksmith:** has a free tier (3,000 runner min/month), but its [quickstart docs](https://docs.blacksmith.sh/introduction/quickstart) say it "is limited to GitHub organizations and not available for personal repositories." Not usable for repos on a personal GitHub account.
- **Ravion:** Individuals plan is free with 2,000 pipeline minutes, but its runner docs say the GitHub App "is installed on a GitHub organization" and "personal accounts aren't supported." It also runs in your own AWS account.
- **StarSling:** 2,000 free minutes in the first month only, not a recurring free tier.
- **Promigence:** $50 signup credit offered on X, not a recurring free tier.
- **Lizard:** 7-day trial, then Pro from $19/month.
- **RunsOn:** free license for open-source and personal non-commercial use, but runners run in your own AWS account, which bills you for the machines.
- **BuildJet:** shut down on March 31, 2026.
- **Garnix:** hosted service shut down on July 15, 2026.
- **SourceHut:** builds.sr.ht requires payment.
- **Northflank, Koyeb, Railway, Fly.io:** hosting platforms with small free tiers, not CI services for GitHub workflows.
- **Cirrus CI:** shut down on June 1, 2026.
- **Earthly:** Earthly Cloud and Satellites, including free tiers, stopped on July 16, 2025.
- **Travis CI:** paid from $15/month. The docs say free trial plans are "currently unavailable". OSS credits for public repos are granted on request.
- **Buddy:** 14-day trial with $5 credit, credit card required. Paid plans start at €99/month.
- **Depot:** paid from $20/month (Developer).
- **Dagger Cloud:** paid from $20/month (Starter). The Dagger CLI itself is open source and runs on any CI.
- **Namespace:** Developer plan is pay-as-you-go with no included minutes.
- **WarpBuild:** $50 in one-time signup credits (promo code `START50`), not a monthly free tier.
- **TeamCity Cloud:** no free tier. TeamCity On-Premises Professional is free (3 agents, 100 build configurations) if you host it.
- **Codefresh:** pricing page now shows Octopus Deploy. Codefresh CI "remains available for customers"; no public free tier found.
- **GitLab CI/CD:** Free gives 400 compute min/month on GitLab.com, and shared runners need card verification. "CI/CD for external repositories" (GitHub mirroring) is Premium/Ultimate only.

## Contributing

Found a changed limit? Open an issue or PR with a link to the official pricing or docs page.

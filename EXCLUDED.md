# Excluded & Not Included

Checked on December 26, 2026. These don't have an ongoing free tier for a personal GitHub account, or no longer exist:

- **Blacksmith:** has a free tier (3,000 runner min/month), but its [quickstart docs](https://docs.blacksmith.sh/introduction/quickstart) say it "is limited to GitHub organizations and not available for personal repositories." Not usable for repos on a personal GitHub account.
- **Ravion:** Individuals plan is free with 2,000 pipeline minutes, but its runner docs say the GitHub App "is installed on a GitHub organization" and "personal accounts aren't supported." It also runs in your own AWS account.
- **RunsOn:** free license for open-source and personal non-commercial use, but runners run in your own AWS account, which bills you for the machines.
- **BuildJet:** shut down on March 31, 2026.
- **Garnix:** hosted service shut down on July 15, 2026.
- **SourceHut:** builds.sr.ht requires payment.
- **Northflank, Koyeb, Railway, Fly.io:** hosting platforms with small free tiers, not CI services for GitHub workflows.
- **Cirrus CI:** shut down on June 1, 2026.
- **Earthly:** Earthly Cloud and Satellites, including free tiers, stopped on July 16, 2025.
- **Travis CI:** paid from $15/month. The docs say free trial plans are "currently unavailable". OSS credits for public repos are granted on request.
- **Depot:** paid from $20/month (Developer).
- **Dagger Cloud:** paid from $20/month (Starter). The Dagger CLI itself is open source and runs on any CI.
- **Namespace:** Developer plan is pay-as-you-go with no included minutes.
- **TeamCity Cloud:** no free tier. TeamCity On-Premises Professional is free (3 agents, 100 build configurations) if you host it.
- **Codefresh:** pricing page now shows Octopus Deploy. Codefresh CI "remains available for customers"; no public free tier found.
- **GitLab CI/CD:** Free gives 400 compute min/month on GitLab.com, and shared runners need card verification. "CI/CD for external repositories" (GitHub mirroring) is Premium/Ultimate only.
- **Boat:** CI needs the $20/month plan or higher. The [CI docs](https://docs.boat.dev/ci) say that on the free trial, or without a plan, boat refuses each job.
- **Monk CI:** the free tier is a 14-day trial. After that, plans start at $10/month ([pricing](https://monkci.com/pricing)).
- **Latchkey:** plans start at $5/month after a 30-day trial, and [pricing](https://latchkey.dev/pricing) says Latchkey on GH (the GitHub Actions `runs-on` path) needs a GitHub organization.
- **BerryBox:** prepaid credit only, from $20 ([docs](https://docs.berrybox.io)). RelayRunner also lists it as refusing personal accounts, and its site says it runs private repositories in GitHub organizations.
- **Celesto:** the only free credit is a one-time $5 trial for 30 days ([docs](https://celesto.ai/docs/ci)).
- **Luxor:** the only free credit is $100 once, the first time you add a payment method ([pricing](https://luxor.ai/pricing)).
- **FlameWill:** prepaid credit only, from $10, and its [docs](https://flamewill.com/docs/) say personal GitHub accounts "cannot run FlameWill" because its runners are organization runners.
- **Homemade:** Hobby is free with 25 machine hours/month, but the [CI runners docs](https://docs.homemade.dev/ci-runners) say to "use repositories owned by a GitHub organization". Hobby CI may also ask for a card to verify the team.
- **Jog:** 5,000 free minutes/month, but only "while you have credits". Jobs don't run until prepaid credit is loaded (from $5 for a person), and [JOG-101](https://usejog.com/why/#JOG-101) means the account hasn't loaded credits yet.
- **Heaven:** prepaid credit only, added from $0.50. No free tier found on its [pricing](https://heaven.dev/pricing) or runner docs.
- **Tuist:** free minutes exist (100 macOS and 2,500 Linux per month, per RelayRunner), but its [runner docs](https://tuist.dev/en/docs/guides/features/runners/ci-providers/github-actions) say Tuist Runners "only run jobs from repositories owned by a GitHub organization, not a personal account".
- **Cloudflare:** no hosted GitHub Actions runner product. Cloudflare Workers Builds and Pages are deploy-on-push services and are already in the CD table.

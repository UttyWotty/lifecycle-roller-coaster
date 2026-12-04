# Deploying

How the public site is hosted for free and how its Anthropic key is protected, step by step. This moved here from
the README.

The app runs on Vercel's free Hobby plan, with a free Upstash Redis database for its limits. Every real reading spends tokens on the host's Anthropic key, so the public site protects that key in four layers:

1. **Per visitor:** 5 readings an hour and 12 a day. After that the visitor sees a friendly message and can still explore sample lives.
2. **Daily budget:** a hard cap on spend across all visitors, $1 a UTC day by default (`DAILY_BUDGET_USD`). Each reading reserves its worst-case cost before calling Claude and settles to the real cost afterwards, so readings started at the same moment cannot overspend.
3. **Bot protection:** Vercel BotID (free Basic mode) blocks scripted requests before any tokens are spent.
4. **Fail closed:** on Vercel, if the limit store is missing or unreachable, Generate refuses to call Claude instead of spending unchecked.

Demo mode (`EXTRACTOR_MODE=fixture`) costs nothing, so it skips the limits.

## Step by step

1. **Make a separate API key with a spend limit.** In the [Anthropic Console](https://console.anthropic.com/), create a workspace for the public site, set a monthly spend limit on it (a little above 30 times the daily budget), and create an API key in that workspace. This is the last line of defence if everything else failed.
2. **Import the repository.** Sign in to [Vercel](https://vercel.com/) with GitHub on the free Hobby plan, choose **Add New → Project**, and import this repository. Leave the framework settings as detected.
3. **Set the production branch.** In **Settings → Environments → Production**, make sure the production branch is `main`, so only releases go live.
4. **Add the limit store.** In the project's **Storage** tab, add **Upstash for Redis** from the Marketplace on the free plan, connect it to the project, and let it add its variables. Under **Settings → Environment Variables**, confirm `KV_REST_API_URL` and `KV_REST_API_TOKEN` (or `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN`) are present.
5. **Add environment variables.** In **Settings → Environment Variables**:

   | Name | Value | Environments |
   | --- | --- | --- |
   | `ANTHROPIC_API_KEY` | the key from step 1 | Production only |
   | `EXTRACTOR_MODE` | `anthropic` | Production only |
   | `EXTRACTOR_MODE` | `fixture` | Preview and Development |
   | `DAILY_BUDGET_USD` | `1` | Production |

   Keeping the key out of Preview means preview deployments of pull requests can never spend tokens.
6. **Check a preview first.** Open any preview deployment, generate a ride, and confirm the demo reading appears. This proves BotID and the security headers work on Vercel at no cost.
7. **Deploy production.** Redeploy `main` (Vercel deploys it automatically on each release). Generate one real ride and check the function log for the token count.

8. **Turn on page counting (optional, free).** In the Vercel dashboard, open **Analytics**, select the project and press **Enable**, then redeploy `main`. The free plan counts up to 50,000 page views a month and pauses counting, never bills, if that runs out. The site only counts on the production deployment.

9. **Read feedback.** Messages from the feedback page are kept in the same Upstash database, newest first, in the list `lrc:feedback` (only the newest 500). In the Upstash console, open the database's **Data Browser** and select that key. Each entry holds the reaction, the message, the language, the day and the release, and nothing about who sent it. Sending is limited to 3 messages an hour per visitor and 200 a day in total, so the free plan cannot be used up.

To pause real readings at any time, set `DAILY_BUDGET_USD` to `0` and redeploy; sample lives keep working.

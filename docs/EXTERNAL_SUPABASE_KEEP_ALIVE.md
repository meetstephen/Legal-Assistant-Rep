# External Supabase keep-alive

The GitHub Actions workflow is a useful first line of defence, but GitHub may automatically disable scheduled workflows after a long period with no repository activity. Configure a free external cron job as an independent fallback.

## Recommended setup: cron-job.org

Create a free job at [cron-job.org](https://cron-job.org) with these values:

| Setting | Value |
| --- | --- |
| URL | `https://gqnwbddrggqmixedpgev.supabase.co/rest/v1/rpc/keep_alive` |
| Method | `POST` |
| Schedule | Every 6 hours: 03:17, 09:17, 15:17 and 21:17 UTC |
| Request body | `{}` |
| Header | `apikey: <your current Supabase publishable/anon key>` |
| Header | `Content-Type: application/json` |
| Header | `Accept: application/json` |

Use the **publishable/anon** Project API key from Supabase Dashboard → Project Settings → API. Do **not** use the `service_role` key in any external cron service.

After saving the job, use the provider's test/run option. A healthy request returns HTTP `200` and a timestamp. A `401` or `403` means the publishable/anon key needs replacing; a `404` means the `keep_alive` function is missing and `supabase/schema.sql` should be run in the Supabase SQL Editor.

The endpoint invokes the project's data-free `public.keep_alive()` RPC: it returns the current database timestamp and does not read or write legal or user records. The external job remains independent of GitHub Actions, so it continues if GitHub pauses scheduled workflows for repository inactivity.

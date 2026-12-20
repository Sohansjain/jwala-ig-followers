# @jwala.ev follower count

Every hour a GitHub Action asks Instagram's official Graph API for the follower count of @jwala.ev and saves it in `followers.json`. GitHub often runs scheduled jobs late or skips them, so the job wakes every 5 minutes and only asks Instagram once the saved count is 55 minutes old. The Jwala EV phone widget reads that file.

`followers.json` holds only the public count, the post count and the time. Your access key stays in GitHub's secret store and is never written to any file.

## One-time setup (about 10 minutes)

1. **Meta developer app.** Go to https://developers.facebook.com/apps, click *Create app*, pick *Other* then *Business*, and name it (for example "Jwala follower counter").
2. **Get a key.** Open https://developers.facebook.com/tools/explorer. Pick your new app at the top right. Under *Permissions* add `instagram_basic`, `pages_show_list` and `pages_read_engagement`. Click *Generate Access Token* and allow access to the Jwala EV Facebook Page and @jwala.ev.
3. **Make it last.** Open https://developers.facebook.com/tools/debug/accesstoken, paste the key, click *Debug*, then *Extend Access Token* at the bottom. Copy the long key it shows.
4. **Turn it into a Page key (does not expire).** Back in the Graph API Explorer, paste the long key in the *Access Token* box, and run `me/accounts`. Copy the `access_token` shown next to the Jwala EV Page.
5. **Give it to GitHub.** In this repo: *Settings > Secrets and variables > Actions > New repository secret*. Name: `IG_TOKEN`. Value: the Page key. Save.
6. **Make the repo public** so the widget can read the count: *Settings > General > Danger Zone > Change visibility > Public*. The repo holds only the count and this code, never the key.
7. **Test it.** *Actions > Update follower count > Run workflow*. After about 30 seconds `followers.json` shows your follower count.

If a run fails, GitHub emails you. The usual cause is an expired key: repeat steps 2 to 5.

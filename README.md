# Instagram Insights by Porter Metrics

Decide what to post next with your own numbers. Claude compares reels, posts and stories, and shows which topics and formats your audience asks for.

## What you can ask

- "What should I post more of?"
- "Compare my reels with my carousels."
- "Which posts got the most saves this quarter?"
- "Which comments are still unanswered?"
- "Publish this photo with this caption."
- "Connect my Instagram business or creator account."
- "Send this data to my Google Sheet every Monday."

## What is included

- **Commands:** `connect`, `performance`, `audit`, `report`, `export`, `top-posts` and `best-format`.
- **Skills:** instagram reporting, instagram audit and instagram publishing and comments, and Porter setup with blends, exports and reports.
- **From Porter's skill gallery:** `social-media-content-brief-writer`, `short-form-video-script-interview`, `short-form-video-storyboard`.
- **Agents:** an analyst and a change reviewer. Neither of them changes anything.

## What it can do in your account

The plugin connects to Porter's server, which uses Meta's official Instagram API with the access you grant when you sign in. Through it, Claude can:

- **Read** the account, posts, stories, comments, mentions and insights.
- **Create** posts and comment replies.
- **Change** comment settings of a post and whether a comment is hidden.
- **Delete** comments. Deleting cannot be undone.
- **Publish** to Instagram, where your followers see it, the media and captions you approve.
- **Create, change and delete** saved blends, scheduled exports and hosted reports in your Porter account.
- **Write** to the Google Sheet or BigQuery table you choose for an export.
- **Share** a report by link or by email with the people you name.
- **Send** to Porter a problem report, when you agree to it.

Claude asks before publishing, spending or deleting. You can keep approval on for every change in your connector settings.

## Data

Your questions go to Porter's server, and Porter queries the platform to answer them. The plugin installs no programs on your computer and has no hooks. To upload a file, Claude runs one short upload step that sends it to Porter or its file storage, and only for a file you choose. See the [privacy policy](https://portermetrics.com/en/privacy-policy/) and the [terms](https://portermetrics.com/en/tos/).

## Get started

```text
/plugin install porter-instagram-insights --marketplace portermetrics/claude-porter-instagram-insights-plugin
```

Sign in to Porter, or create your account there, and ask "connect my account". You need access to the Instagram business or creator account you want to use.

Support: support@portermetrics.com

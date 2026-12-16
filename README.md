# Tidela for Claude

Tidela keeps a company's customers, jobs, deals and people in one shared workspace. This plugin connects Claude to your Tidela workspace and adds five ready-made skills, so Claude knows the steps for everyday sales and project work, not just the tool names.

## Skills

- **Daily briefing:** what's overdue, what's on today, emails that need you, deals to watch, and one suggested first move.
- **Call prep:** a one-screen brief on a company or person before a call: who's who, where deals and jobs stand, recent history, open loops, goals and questions.
- **Pipeline review:** the open pipeline by stage, deals to discuss first, and a clean-up list of deals missing basics.
- **Follow-up draft:** a short follow-up email written from Tidela's facts and your notes. You send it yourself.
- **Call notes to Tidela:** paste your notes and Claude proposes a call note, deal changes, tasks and new contacts. Nothing is saved until you approve it.

## Use it

1. Add the plugin, then connect the bundled **Tidela** connector and sign in with your own Tidela login. On Team and Enterprise plans, an Owner adds the connector for the organization first.
2. Ask in plain words, for example "Brief me on BlueRiver Earthworks before my call", "What's on my plate today?", "Review my pipeline", or paste call notes and say "Update Tidela from these notes".

You need a Tidela workspace. Learn more at [tidela.ai](https://tidela.ai).

## Data and safety

- The plugin talks only to your Tidela workspace at `https://app.tidela.ai/mcp`, using your own sign-in. Claude sees only what you can see in Tidela.
- Tools work on one record at a time. There is no delete, bulk or export tool, and no tool sends email.
- The connector can also act on Tidela's email plans when you approve one: file an email to records (everyone who can see those records can read it), save attachments to a linked OneDrive or SharePoint folder, create a follow-up task, and, only when you name it, post a note to a linked Procore project's Daily Log, which other companies on that Procore project can see. It never sends, moves or deletes mail.
- Like a change made in the app, creating or updating a record (for example moving a deal to a new stage) can start your workspace's own automations, which an admin may have set to send email, add a contact to an email sequence, or call a webhook.
- The plugin itself stores nothing. Privacy policy: [tidela.ai/legal/privacy.html](https://tidela.ai/legal/privacy.html). Support: [tidela.ai/contact.html](https://tidela.ai/contact.html).

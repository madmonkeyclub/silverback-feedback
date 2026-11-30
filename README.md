# Silverback feedback

Where anyone using [Silverback](https://madmonkey.club/silverback/) reports a bug, suggests an idea, or asks to join the pilot. Silverback's code is private; this tracker is public.

- **Report a bug:** [New bug report](../../issues/new?template=bug.yml). A failed run's comment has a link that fills this in for you.
- **Suggest an idea:** [New idea](../../issues/new?template=idea.yml).
- **Join the pilot:** [Request access](../../issues/new?template=access.yml). There's no immediate access: each request is read and approved by hand.

From a repo where Silverback runs, you can also start a comment on any issue or pull request (not in a code review) with `@silverbackbot bug <what happened>`, `@silverbackbot idea <what you want>`, `@silverbackbot feedback <anything>` or `@silverbackbot wrong <what it got wrong>`. That goes privately to Silverback's owner, with a link back to your comment.

**What we ask for:** what happened, and the run's ID and version when there is one. Never your code, your issues, or anything about how your product works. Everything here is public, so remove anything private before you submit.

## What Silverback can do in your repo

Before you install the App, here is what it gets and what it does with it.

**Permissions the App asks for:** read and write on Actions, contents, issues, pull requests and workflows; read-only on checks and metadata. It gets them only on the repos you choose when you install it.

**What it writes:**
- A set-up pull request: a `.silverback/` folder (the factory, as plain text you own), a CI workflow that runs the same checks Silverback does, and issue forms. Nothing runs until you merge it.
- On issues you label `silverback`: a plan pull request, then one issue and one pull request per piece of work, and comments on them.
- Labels named `silverback` and `silverback:*`, and two pinned issues: a dashboard and a factory health page.
- A `silverback-map` branch with a map of your repo. Its other work goes on `silverback/…` branches and reaches your default branch only through a merged pull request.

**What waits for you:** by default, merging the plan, merging every pull request, and closing a finished spec. If you let Silverback merge pull requests itself (`build: false` under `human:` in `.silverback/factory.yaml`), each one gets one of four outcomes, decided in code and explained on the pull request:
- **One question:** what a revert can't undo or what judges later changes (migrations, CI and workflow files, `.env`, Silverback's settings, paths you mark risky) still waits for your approval.
- **Back:** returned to the developer agent when it removed tests the issue doesn't name, or still owes proof.
- **Merge + digest:** dependency changes and silenced warnings merge, then appear on the dashboard for a week with a revert link.
- **Merge:** everything else, once its checks pass.

**What it costs:** each run stops at its own budget, and Silverback starts nothing more in a day once the limits in `.silverback/factory.yaml` are reached. A small spec (three features) cost about $8 at list price, measured once.

**Stop at any time:** remove the `silverback` label from an issue and Silverback starts no new run on it; uninstall the App to stop it everywhere.

# 10.1 - Release Notes

Version 10.1 builds on the Git based version control we introduced in :docs-link[10.0]{id="releases/10_0"}. Moving work between branches is now much smoother, environment variables are back, and merging is clearer than ever. Alongside that, we've rebuilt the Toca Agent from the ground up, added diagnostics for your bots, and given you a way to find out which indexes your tables are missing.

We've also launched the Toca MCP server, which lets AI assistants such as Claude work directly with your Toca platform.

## What's New

### Workspace Versioning

#### Stash and Pop

You can now _stash_ your uncommitted changes, which takes them out of your branch and puts them on a _save for later_ pile, then _pop_ them back onto the same branch or a different one whenever you're ready. This is handy if you've made changes on the wrong branch, or you want a clean branch before merging.

- Give each stash a message so you can tell them apart later.
- When popping, you'll see a list of all your stashes. Click on one to see every file in it before you apply it.
- If you switch branches with uncommitted changes, Toca will now let you know and offer to stash them for you. If you'd rather not be reminded, tick _Don't show again_.

You can find out more about stashing and popping :docs-link[here]{id="workspaces/stash_pop"}.

#### Take your changes with you to a new branch

Ever started making changes and then realised they should really be on their own branch? When you create a new branch while you have uncommitted changes, you can now choose what happens to them:

- Leave them on the current branch
- Bring them to the new branch
- Keep them on both branches

#### Environment Variables

Environment variables are back, and this time they work with version control. When creating or editing a Text, Number or True/False datastore parameter, you can tick it as an _environment variable_. Its value then stays on the branch rather than being saved to Git, so each branch (for example your `dev` and `main` branches) can have its own value. Passwords and identities already work this way, so you don't need to tick anything for those.

- Environment variables are marked with an _Env_ chip in the datastore's list of variables.
- When you create a branch, pull, merge or import, Toca asks you for any values that are missing, with the other branch's value ready to pick from a dropdown. You can type your own value instead, or press _Set later_ and come back to it.
- Merging asks for values as part of the merge dialog, so nothing is lost if you choose to delete the source branch.
- If you want a value to stay empty on purpose, tick the box to mark it as explicitly empty and it won't be flagged as needing a value.
- The workspace home page shows how many environment variables still need a value, with a button to set them.
- Data transfer, export and import all carry environment variable values. Passwords and identities are never included in an export.

#### Improved merging

The merge dialog has had a makeover and now has a _Basic_ and an _Advanced_ mode.

- Basic mode offers a few common choices and sets the merge type and whether to delete the source branch for you. The recommended option changes depending on whether you're merging into `main`.
- A merge message is filled in for you once you've picked the source and target branches.
- You can stash the target branch's changes straight from the merge dialog.
- The `main` branch can no longer be deleted as part of a merge.
- If an app has been deployed from a branch you're about to delete, you'll be warned first.

#### Datastores merge more cleanly

Datastores are now saved to Git as lots of small files (one for each parameter, table column, index and so on) rather than one big file. This means two branches that change different parts of the same datastore can now be merged without conflicting.

Your existing workspaces are converted automatically. You'll see a one-off commit called _Split datastore changes_ by _Toca Git_ when this happens, so don't be alarmed!

To go with this, the list of changes in the version control panel is now grouped into an expandable tree, so you can see exactly which table, column or index has changed. Diffs are available for all of these, and the conflict dialog has been given a spruce up too.

#### App groups and roles in version control

An app's groups and roles, along with the permissions set on its pages, are now tracked in version control. This means they can differ between branches and you can see a diff of any changes. If you'd rather keep them the same on every branch, you can turn tracking off in the app's Authentication settings.

#### See what's been deployed

The deploy card for each of your apps now shows which branch and commit it was deployed from, and how many commits it is ahead or behind your branch. Clicking on it shows your branch's history, with any commits that aren't live yet marked as _Not deployed_.

#### Other version control improvements

- **Incoming commits:** the version control panel now lists the commits waiting to be pulled from the remote, and you can click on one to see what's in it.
- **Live updates:** when another user stages, discards or commits a change, your version control panel updates straight away.
- **Search by SHA:** you can now search commit lists by a commit's SHA.
- **Disconnect from a remote:** you can now disconnect a workspace from its remote repository, and connect it again later.

### Datastores

#### Suggested Indexes

Slow automations and apps are often caused by queries that a table has no index for. You can now find these from a new wand button on a table's _Indexes_ tab, or a view's _Config_ tab.

Toca looks at the queries your activities and apps run against the table and recommends the indexes that would help them. For each recommendation you can see:

- The queries it would serve, and how often they run
- Roughly how big the index would be, and how long it would take to create
- How many rows each query reads now, compared with how many it would read with the index

Recommendations are ranked so the ones that would make the most difference come first. Pressing _Review and create_ opens the Add Index dialog filled in for you, so you can check it before it's created. Queries that no index can help are listed too, along with the reason why.

You can find out more about Suggested Indexes :docs-link[here]{id="projects/automation/datastores/tables/suggested_indexes"}.

#### Data export

When exporting data, the output now defaults to _SQL Inserts_.

### Apps

#### Check if a user is in a group

The User data chip's _Groups_ option can now return `true` or `false` depending on whether the signed-in user belongs to any of the groups you select. Leave the selection empty to get the list of the user's group IDs as before. This option is available when the app's groups and roles are tracked in version control, which they are by default. It makes it much easier to show or hide parts of your app for particular groups.

#### Default values for In-Page Variable data chips

You can now give an In-Page Variable data chip a default value (Text, Number or True/False), which is used whenever the variable doesn't have a value yet.

### Automation

#### Bot Diagnostics

You can now see what's happening on your bots without needing access to the machine they run on. Open a bot from **Admin > Bots** and go to the new _Diagnostics_ tab, or use the _Diagnostics_ tab in the Activity Designer's console to see the bot your activity runs on. It has four sections:

- **Resources:** CPU, memory and storage for the machine, the Agent and each service.
- **Service Crashes:** a history of crashes with a report for each one, and a crash bundle you can download and send to our support team.
- **Logs:** follow the Agent's or a service's log live, download it, and change a service's log level without restarting it.
- **Python Sidecar:** recent requests to and responses from the Python sidecar, including screenshots.

You can find out more about Bot Diagnostics :docs-link[here]{id="admin/bots/diagnostics"}.

#### The new Toca Agent

The Toca Agent has been rebuilt from the ground up, with a cleaner interface and a big focus on reliability.

- **Recovers by itself:** a service that crashes is restarted automatically, and the Agent itself is restarted if it crashes or stops responding.
- **Safer updates:** services are downloaded and checked while the old version keeps running, and put back if an update fails. Downloads now show their progress.
- **New Settings page:** change the Agent's connection details after setup, without reinstalling.
- **More platforms:** Linux bots can now run on ARM64 machines, and the Linux installer supports Fedora as well as Ubuntu. Our Docker bot image is now based on Ubuntu 26.04.

When choosing default service versions in the Admin section, each version is now listed once with the architectures it's available for (for example `x64 · arm64`), along with a warning if your bots run on an architecture that the version hasn't been built for.

#### Nested data chips

Bots can now use a data chip inside another data chip. The innermost chip is worked out first, so something like `@@Convert.ToInt32("$$number$$") + 1@@` now works as you'd expect.

#### Other automation improvements

- **Easier debugging:** when an action fails, the error now tells you which line of the action it failed on.
- **Lighter bots:** bots use a lot less memory, and Stateless bots are much faster when running several activities at the same time.
- **File Drive files in text inputs:** a File Drive data chip in a text input, such as a Python command, is now replaced with the path to the downloaded file.
- **Schedules:** a project's schedules list now shows the workflow each schedule runs.

### TDK

- **Push an action to the Hub on its own:** published action versions now have a _Push to Hub_ button, just like helpers, app actions and app components. Actions pushed this way need platform version 10.0.0 or later.

### Toca MCP Server

Toca now has an MCP (Model Context Protocol) server, so AI assistants such as Claude can work with your Toca platform directly. Ask them to look into a failing job, build an activity or an app page, query a table or find where something is used, and they'll do it using the same permissions you have.

- Connect your AI assistant to `https://mcp.<your platform address>/mcp` and sign in with a personal access token, which you can create in **Admin > Tokens** (see :docs-link[Tokens]{id="admin/tokens"}).
- The assistant only sees the tools your roles allow, and works on the workspace and branch you choose.
- It can work with workspaces, projects, activities, workflows, schedules, listeners, connectors, apps and pages, datastores, jobs, packs and TDK components, and can search the Toca Academy for guidance.
- Anything it creates or changes in the TDK is saved as a draft, so nothing is published without being reviewed.

## Bug Fixes

A number of bug fixes were included in this release across the platform.

> Contact <support@toca.io> for a full list of bug fixes included within this release.

## Deprecated

Nothing has been deprecated in this release.

---

**Happy Building!**

---

## Previous Releases

- :docs-link[10.0]{id="releases/10_0"}
- :docs-link[9.0]{id="releases/9_0"}
- :docs-link[8.2]{id="releases/8_2"}
- :docs-link[8.1]{id="releases/8_1"}
- :docs-link[8.0]{id="releases/8_0"}
- :docs-link[7.10]{id="releases/7_10"}
- :docs-link[7.9]{id="releases/7_9"}
- :docs-link[7.8]{id="releases/7_8"}
- :docs-link[7.7]{id="releases/7_7"}
- :docs-link[7.6]{id="releases/7_6"}
- :docs-link[7.5]{id="releases/7_5"}

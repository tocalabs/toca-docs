# Bot Diagnostics

Diagnostics lets you see what is happening on the machine a Bot runs on without having to log in to it. It is fetched live from the Agent, the program that installs, starts and looks after the Bot's services, so it shows the same information as the **Diagnostics** page in the Agent app itself.

Use it when a Bot is slow, keeps going `Offline` or `Unknown`, or an activity fails in a way the :docs-link[Console]{id="projects/automation/activities/console"} doesn't explain.

## Where to find it

### Admin -> Bots

Open `Admin` -> `Bots`, select a Bot and choose **Diagnostics** from the menu on the left, below **Executions**. It is disabled while the Bot's Agent is stopped, as there is nothing to ask.

All four sections are available here as tabs.

### Activity Designer

Diagnostics can also be shown in the Activity Designer, as a **Diagnostics** tab beside **Console**, **Watchlist** and **Breakpoints**. It shows the Agent of the Bot the activity runs on, so you can watch the Bot's log while you run the activity.

The tab is off by default. To turn it on, open your user profile, go to **Settings** and switch on **Show diagnostics in Activity Designer**.

In the Activity Designer the tab has **Logs**, **Python Sidecar** and **Resources**. The **Logs** section opens on the log of the service that runs the activity: the `Bot` log for a GUI Bot or GUI Bot Pool, and the `Stateless` log for a Stateless Bot. It only asks the Agent for information while the tab is open.

> For a Stateless activity the tab shows the Agent of the Stateless service that is free at the time. If a Bot is not selected, or its Agent is not running, the tab says so instead.

## Sections

| Section | What it shows |
| :--- | :--- |
| :docs-link[Resources]{id="admin/bots/diagnostics/resources"} | The CPU, memory and storage the machine, the Agent and each service are using. |
| :docs-link[Service Crashes]{id="admin/bots/diagnostics/crashes"} | How often each service has crashed, whether it is being restarted, and a report for each crash. |
| :docs-link[Logs]{id="admin/bots/diagnostics/logs"} | The Agent's or a service's log as it is written, with the option to change how much it logs. |
| :docs-link[Python Sidecar]{id="admin/bots/diagnostics/python"} | The recent requests the Python service has handled, with each request and response. |

## Troubleshooting

**"The Agent did not answer. It may need updating to a version with diagnostics."**

The Agent on the Bot's machine is older than the diagnostics feature, or it did not reply in time. Check the Bot is `Online`, then update the Agent on that machine and try again.

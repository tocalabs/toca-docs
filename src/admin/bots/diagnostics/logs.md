# Diagnostics: Logs

The Logs section follows the log of the Agent, or of one of the Bot's services, as it is written, much like `tail -f`. Lines are coloured the way they are in a console, so warnings and errors stand out.

## Following a log

Choose the log to follow from the first list in the toolbar. It opens on the Agent's log, or in the Activity Designer on the log of the service that runs the activity. Services that haven't written a log yet are listed too, so you can lower their level to get one; the section waits for their file to appear.

New lines appear every second. The log follows on to the next day's file at midnight, and starts again from the top if the file is emptied, replaced or deleted. A note in the log tells you when this happens. If the log is written faster than it can be shown, older lines are skipped and a note says how much was skipped.

Following a log never locks its file, so the service carries on writing to it and it can still be deleted.

> Only the most recent 5,000 lines are kept on screen. Download the log to see all of it.

## The toolbar

| Control | What it does |
| :--- | :--- |
| Log list | Chooses the log to follow. |
| Level list | Changes how much the Agent or service logs. See [Log levels](#log-levels). |
| **Scroll to end** | Keeps the newest line in view. Scrolling up to read turns it off, and scrolling back to the bottom turns it on again. |
| **Wrap lines** | Wraps long lines rather than scrolling sideways. |
| **Pause** / **Resume** | Stops showing new lines while you read, and carries on from where it was when resumed. |
| **Clear the log** | Clears what is shown and carries on following. It doesn't change the log file. |
| **Download** | Downloads the whole of the log's file, not just the lines shown. |

The refresh button at the bottom looks for new logs and reads the log again from its end, resuming it if it was paused.

## Log levels

Each service logs at a level, and only writes lines at that level and above:

| Level | What is written |
| :--- | :--- |
| `Verbose` | Everything, in the most detail. |
| `Debug` | Detail for looking into a problem. |
| `Information` | What the service is doing. |
| `Warning` | Problems the service could carry on from, and anything above. |
| `Error` | Failures. |
| `Fatal` | Failures that stop the service. |

Services log at `Warning` and above unless their level is lowered, so a quiet log can go a long time without a new line. Choosing a level from the list changes it straight away, without restarting anything, and it is kept after a restart. A note in the log says when it has changed.

> Choose `Debug` or `Verbose` while you look into a problem, then set the level back to `Warning`. Detailed logs grow quickly and take up disk space on the Bot's machine.

If the level list shows **Fixed level**, that log's level can't be changed from here.

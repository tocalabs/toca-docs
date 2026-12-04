# Diagnostics: Logs

The log of the Agent, or of any of the Bot's services, as it is written. Lines are coloured the way they are in a console, so warnings and errors stand out.

## Following a log

Every log can be followed, from `Admin` -> `Bots` and from the Activity Designer. `Admin` -> `Bots` starts on the Agent's log, and the Activity Designer starts on the log of the service running the activity. Services that haven't written a log yet are listed too, so you can lower their level to get one.

New lines appear within a second of being written. Services start a new log file each day, and the log moves on to the new file at midnight. If the file is emptied, replaced or deleted, the log starts again from the top of the file. A note in the log says when either happens. If lines are written faster than they can be shown, the oldest are skipped and a note says how much.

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

The default log level is `Warning`. A new level takes effect immediately, without restarting the service, and is kept when the service restarts.

> Choose `Debug` or `Verbose` while you look into a problem, then set the level back to `Warning`. Detailed logs grow quickly and take up disk space on the Bot's machine.

If the level list shows **Fixed level**, that log's level can't be changed from here.

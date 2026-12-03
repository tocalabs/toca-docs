# Diagnostics: Service Crashes

The Service Crashes section shows how often each of the Bot's services has crashed, how the Agent is recovering them, and a report for each crash that helps you find out why.

## How the Agent recovers a service

If a service stops unexpectedly, the Agent starts it again. It waits longer after each crash, so a service that keeps crashing can't overload the machine, and it stops trying after 5 crashes in 30 minutes. Once restarts are suspended the service stays stopped until it is started again, from the **Services** tab in `Admin` -> `Bots` or from the Agent app.

If the Agent itself crashes it is started again, and records the crash when it starts. It appears in this section as `Agent`.

## Summary

| Row | What it shows |
| :--- | :--- |
| **Crashes** | How many crashes there have been in the last 24 hours and across how many services, and how many are recorded in all. |
| **Restarts** | How many services have had their restarts **Suspended**, and which, and how many are **Pending**, waiting to be started again after a crash. |

Suspended restarts and crashes in the last 24 hours are highlighted, as they need looking at.

## Services

A row for each service that has crashed, with:

- **Recovery**: what is happening to the service now, for example `Restarting in 30s`, `Restarted`, or `Restarts suspended. Start the service to try again`;
- **Last 24h** and **Recorded**: how many times it has crashed recently and in all;
- **Last crash**: how long ago it last crashed;
- **Ran for**: how long it ran before its last crash, or `Did not start` if it crashed while starting.

Select the reset button at the end of a row to delete that service's recorded crashes, with their reports and memory dumps, and start counting its crashes again. **Reset All Crashes** does the same for every service. You are asked to confirm first, as this can't be undone.

> Resetting a service's crashes is useful once you have fixed the cause, so that new crashes stand out and its crash count starts again from zero.

## Crash History

Every recorded crash, newest first. Choose a service from the list beside the heading to only see that service's crashes. Each crash shows when it happened, the service and its version, how long it ran, its exit code, how many times in a row it had crashed, and its **Outcome**:

| Outcome | Meaning |
| :--- | :--- |
| `Restart after …` | The Agent restarted the service after waiting the time shown. |
| `Restarts suspended` | The service crashed too often, so the Agent stopped restarting it. |
| `Automatic restarts off` | Automatic restarts are turned off, so the service was left stopped. |
| `Agent started again` | The Agent itself crashed and was started again. |

## Crash reports

Select a crash to open its report below the history. It shows:

- the service's version, how long it ran, its exit code and how many crashes there had been in a row and in the crash window;
- whether a memory dump was kept;
- the CPU and memory the service and the machine were using just before the crash;
- **Console output**: what the service wrote just before it crashed, which usually includes the error. Error lines are highlighted;
- **Log**: the end of the service's log file;
- **Resources in the last minute**: the service's CPU, memory and process count as they were measured in the minute before the crash.

Crashes recorded by an older Agent may have no report.

### Downloading a crash bundle

Select **Download Crash Bundle** to download a zip of the report, the service's log for that day up to the crash, and its memory dump. The Agent uploads the bundle to the platform's file store, so it may take a moment for a large dump.

Memory dumps are about the size of the memory the service was using, so only each service's 3 most recent crashes keep theirs. Send the crash bundle to Toca.io support if you need help finding the cause of a crash.

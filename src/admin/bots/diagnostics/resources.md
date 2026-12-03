# Diagnostics: Resources

The Resources section shows what the Bot's machine, its Agent and each of its services are using. It refreshes every 5 seconds, which is how often the Agent measures them, and you can refresh it straight away with the refresh button at the bottom.

Figures at 90% or more, such as a nearly full disk or the machine's memory running out, are highlighted.

## Summary

| Row | What it shows |
| :--- | :--- |
| **Machine** | The CPU and memory the whole machine is using, including programs that aren't part of Toca. |
| **Services** | The CPU and memory the running services are using between them, and how many of the installed services are running. |
| **Agent** | The CPU and memory the Agent itself is using, its peak memory over the last minute, its managed (.NET) memory, its thread count and how long it has been running. |
| **Storage** | Each disk, how full it is, and how much space is free. |

## Services

A row for each installed service, such as `Bot`, `Stateless`, `Screen` and the Python sidecar, with:

- its state, for example `Running` or `Stopped`;
- the CPU and memory it is using now;
- its peak memory over the last minute;
- how many processes it is running, as some services start processes of their own.

A service that isn't running shows `—` in place of its figures.

## Using it

- **A Bot that is slow or unresponsive**: check the **Machine** row. CPU or memory close to 100% means the machine is too small for what it is running. See the recommended specifications on the :docs-link[Bots]{id="admin/bots"} page.
- **Memory that keeps climbing**: a service whose memory grows from one refresh to the next, without coming back down, may run out of memory and crash. Check :docs-link[Service Crashes]{id="admin/bots/diagnostics/crashes"} for it.
- **A full disk**: services can't write their logs, downloads or action builds once the disk is full. Free some space on the machine.

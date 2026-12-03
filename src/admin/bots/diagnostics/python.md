# Diagnostics: Python Sidecar

The Python sidecar is the `Python` service that runs beside the Bot and Stateless services. Many actions hand their work to it: reading text from the screen and finding images on it, browser automation, reading and writing CSV and Excel files, PDF tools, the :docs-link[Data Processor]{id="miscellaneous/data_processor"}, the clipboard, and running your own Python code. The Python Sidecar section shows the requests it has handled recently, with each request and its response, which helps when one of those actions fails or returns something unexpected.

Requests and responses can include screenshots several megabytes in size, so this section doesn't refresh on its own. Select the refresh button at the bottom to load the latest requests.

## Summary

| Row | What it shows |
| :--- | :--- |
| **Sidecar** | Whether the sidecar is `Running` or `Not responding`, and the address the Bot reaches it on (`http://127.0.0.1:8282`). |
| **Requests** | How many recent requests there are (the sidecar keeps its last 50), how many **Failed** with an error status, and the **Slowest** request and how long it took. |

A sidecar that is not responding, and failed requests, are highlighted. If the Agent couldn't read the requests it says why above the list.

## Requests

Each request is listed with when it was made, the route it called, the status it answered with and how long it took. Expand a request to see:

- **Request**: what the Bot sent the sidecar;
- **Response**: what the sidecar sent back.

Both are shown as indented JSON. Screenshots in them are drawn as images above the JSON, so you can see exactly what the sidecar was looking at.

## Using it

- **The sidecar is not responding**: the Python service may not be installed, may be stopped, or may have crashed. Check its state in :docs-link[Resources]{id="admin/bots/diagnostics/resources"} and :docs-link[Service Crashes]{id="admin/bots/diagnostics/crashes"}.
- **An action failed**: find its request by the time and route, and read the response for the error the sidecar returned.
- **An action found the wrong thing on screen**: compare the screenshot in the request with what you expected the screen to show at that point.

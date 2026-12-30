# ELKTrail: Live Tail & Log Viewer for Kibana

![ELKTrail: Stop refreshing Kibana. Live log lines every second, right in Chrome.](banner.png)

**A free Chrome extension that streams your Kibana logs live, like tail -f.** Watch, search and filter logs in the side panel while you work in other tabs.

[Install from the Chrome Web Store](https://chromewebstore.google.com/detail/epfaoiejniggbngjfdmekdhacacfgiai) | [Website](https://www.clizsec.com/en/projects/elktrail) | [How to live tail logs in Kibana 9](https://www.clizsec.com/en/projects/elktrail/kibana-live-tail)

![ELKTrail showing live log lines from Kibana](elktrail.png)

## Why

Kibana 9.0 removed the Logs Stream page and its Stream live button. Discover is good for investigating, but it reloads results instead of following them. ELKTrail adds new lines to a running list.

## What it does

- New lines every second, adjustable from 0.5 to 30 seconds
- Search by typing: words, "exact phrases", -exclude, host:web, AND / OR. KQL and Lucene work too
- Click a host, severity or request ID to filter on it
- Several searches in tabs, each with its own Live and Pause
- Scroll up to load older lines, or open the same search in Discover

## How to use it

1. Install ELKTrail, then open Kibana and sign in
2. Click the ELKTrail icon to open the side panel, then press the Live button
3. Type a search, or click any value in a line to filter on it

## Requirements

- Google Chrome, and Kibana open and signed in
- Elastic Cloud, Kibana on your own domain, or Kibana on localhost. Your own domain needs ELKTrail 1.7.0 or newer, and Chrome asks you to allow that one site

## Privacy

- Runs in your browser. No account, no API keys and no analytics
- It talks only to your own Kibana, using the session you are already signed in with
- Logs stay in the browser's memory. They are never saved to disk or sent to the developer
- Read the full [privacy policy](https://www.clizsec.com/en/elktrail/privacy)

## Questions and bugs

Open an issue here or write to hello@clizsec.com. Please remove private data from logs and screenshots first. The source code is not published in this repository.

Made by [Mark Liapustin (clizSec)](https://www.clizsec.com). Independent project, not affiliated with or endorsed by Elastic.

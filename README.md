# Hi, I'm Jan

I like building software that solves a concrete problem. So far that has meant web and mobile apps, plus a fair amount
of experimenting to learn how the whole process works, from the first idea to deployment.

## Projects

### [GoGdańsk](https://github.com/jpajak479/gogdansk)

<p><a href="https://github.com/jpajak479/gogdansk"><img align="left" src="https://raw.githubusercontent.com/jpajak479/gogdansk/main/docs/screenshot.jpg" width="280" alt="GoGdańsk: map of Gdańsk with the journey planner panel"></a></p>

A public transport journey planner for Gdańsk that also tells you when to leave. Algorithms, backend, frontend and deployment in one project.

`Python` `FastAPI` `React` `TypeScript` `SQLite`

<details>
<summary>More</summary>

- My own implementation of the RAPTOR routing algorithm, run over a time window.
- Live delays from the city transit authority (ZTM); every time is marked as timetable, live, estimate or user rule.
- Saved routes with personal rules, walking along real streets from OpenStreetMap.
- 1000+ backend tests (99% coverage) and CI on GitHub Actions. The interface is in Polish.

[Repository](https://github.com/jpajak479/gogdansk) · [Live version](https://jpajak479.pl/gogdansk/) · [Description in English](https://github.com/jpajak479/gogdansk/blob/main/README.en.md)
</details>

<br clear="left">

### [Monitor tarczycy](https://github.com/jpajak479/MonitorTarczycy)

<p><a href="https://github.com/jpajak479/MonitorTarczycy"><img align="left" src="https://raw.githubusercontent.com/jpajak479/MonitorTarczycy/main/docs/screeny/03_kalendarz.png" width="132" alt="Month calendar with sample entries, dark mode"></a><a href="https://github.com/jpajak479/MonitorTarczycy"><img align="left" src="https://raw.githubusercontent.com/jpajak479/MonitorTarczycy/main/docs/screeny/05_jasny.png" width="132" alt="Month calendar with sample entries, light mode"></a></p>

An Android app for ticking off a daily medication dose from a home screen widget. Works fully offline.

`Kotlin` `Android` `SQLite`

<details>
<summary>More</summary>

- One tap on a 1×1 ring widget records the dose, with a 10-second undo.
- Month calendar with taken and missed days, manual entries and a PDF report.
- No account and no internet permission; entries are stored on the phone.
- Plain Android views, APK of about 2.7 MB. The interface is in Polish.

[Repository](https://github.com/jpajak479/MonitorTarczycy) · [Animated tutorial](https://github.com/jpajak479/MonitorTarczycy/blob/main/README.en.md#tutorial) · [Interactive tutorial](https://jpajak479.pl/monitortarczycy/) · [Download APK](https://github.com/jpajak479/MonitorTarczycy/blob/main/monitor-tarczycy.apk)
</details>

<br clear="left">

### [YouTube Live Notifier](https://github.com/jpajak479/yt-live-notifier)

<p><a href="https://github.com/jpajak479/yt-live-notifier"><img align="left" src="https://raw.githubusercontent.com/jpajak479/yt-live-notifier/main/docs/screeny/pulpit.jpg" width="280" alt="YouTube Live Notifier dashboard with sample data"></a></p>

Watches selected YouTube channels and sends a Telegram alert when one of them goes live. Automation and monitoring with a web panel.

`Python` `FastAPI` `PostgreSQL` `React` `TypeScript` `Docker`

<details>
<summary>More</summary>

- Two-step detection: the channel's live page first (no API quota), then one cheap API call to confirm.
- One alert per stream, also after restarts.
- A background worker checks the channels; the panel shows whether monitoring works and how fast alerts arrived.
- Runs with Docker Compose. The interface is in Polish.

[Repository](https://github.com/jpajak479/yt-live-notifier) · [Description in English](https://github.com/jpajak479/yt-live-notifier/blob/main/README.en.md)
</details>

<br clear="left">

### [ciepło.](https://github.com/jpajak479/cieplo)

<p><a href="https://github.com/jpajak479/cieplo"><img align="left" src="https://raw.githubusercontent.com/jpajak479/cieplo/main/docs/screeny/przeglad.jpg" width="280" alt="Heat meter log overview with sample data"></a></p>

A log of heat meter readings with photos. Turns manual readings into consumption, cost and trends.

`TypeScript` `React` `Node.js` `Express` `SQLite`

<details>
<summary>More</summary>

- Each reading has a photo of the meter; the app calculates consumption and the daily average.
- Heating season summary, estimated cost and handling of meter resets.
- Charts next to the daily outdoor temperature (Open-Meteo).
- Works on a phone. The interface is in Polish.

[Repository](https://github.com/jpajak479/cieplo) · [Description in English](https://github.com/jpajak479/cieplo/blob/main/README.en.md)
</details>

<br clear="left">

## Technologies I've used in these projects
- **Languages:** Python, TypeScript, Kotlin
- **Frameworks and tools:** FastAPI, React, Node.js (Express), SQLite, PostgreSQL, Docker, Linux

## How I work
I use AI tools in my development workflow, particularly for analysis, implementation and testing. I review and verify
the results instead of treating generated output as automatically correct.

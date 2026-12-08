# Hi, I'm Jan

I like building software that solves a concrete problem. So far that has meant web and mobile apps, plus a fair amount
of experimenting to learn how the whole process works, from the first idea to deployment.

## Projects

<table>
<tr>
<td width="300" valign="top"><a href="https://github.com/jpajak479/gogdansk"><img src="https://raw.githubusercontent.com/jpajak479/gogdansk/main/docs/screenshot.jpg" width="280" alt="GoGdańsk: map of Gdańsk with the journey planner panel"></a></td>
<td valign="top">

### [GoGdańsk](https://github.com/jpajak479/gogdansk)
A public transport journey planner for Gdańsk that also tells you when to leave.

`Python` `FastAPI` `React` `TypeScript` `SQLite`

<details>
<summary>More</summary>

- Shows several ways to get there, with up to two transfers, instead of a list of next departures.
- My own implementation of the RAPTOR routing algorithm, run over a time window, so it can say
  "leave 12 minutes later and arrive at the same time".
- Live delays from the city transit authority (ZTM); every time is marked as timetable, live, estimate or user rule.
- Saved routes with personal rules, walking along real streets from OpenStreetMap, an interactive map.
- 1000+ backend tests (99% coverage) and CI on GitHub Actions. The interface is in Polish.

[Repository](https://github.com/jpajak479/gogdansk) · [Live version](https://jpvibes.pl/gogdansk/) · [Description in English](https://github.com/jpajak479/gogdansk/blob/main/README.en.md)
</details>
</td>
</tr>
<tr>
<td width="300" valign="top" align="center"><a href="https://github.com/jpajak479/MonitorTarczycy"><img src="https://raw.githubusercontent.com/jpajak479/MonitorTarczycy/main/docs/screeny/03_kalendarz.png" width="132" alt="Monitor tarczycy: month calendar with sample entries, dark mode"></a> <a href="https://github.com/jpajak479/MonitorTarczycy"><img src="https://raw.githubusercontent.com/jpajak479/MonitorTarczycy/main/docs/screeny/05_jasny.png" width="132" alt="Monitor tarczycy: month calendar with sample entries, light mode"></a></td>
<td valign="top">

### [Monitor tarczycy](https://github.com/jpajak479/MonitorTarczycy)
An Android app for ticking off a daily medication dose from a home screen widget.

`Kotlin` `Android` `SQLite`

<details>
<summary>More</summary>

- One tap on a 1×1 ring widget records the dose; for 10 seconds the ring offers an undo.
- Month calendar with taken and missed days, manual entries and a PDF report for a chosen period.
- No account and no internet permission; entries are stored on the phone.
- Plain Android views without AndroidX or Compose, so the APK is about 2.7 MB.
- A 3D tutorial (Three.js) is built into the app. The interface is in Polish.

[Repository](https://github.com/jpajak479/MonitorTarczycy) · [Animated tutorial](https://github.com/jpajak479/MonitorTarczycy/blob/main/README.en.md#tutorial) · [Download APK](https://github.com/jpajak479/MonitorTarczycy/blob/main/monitor-tarczycy.apk)
</details>
</td>
</tr>
<tr>
<td width="300" valign="top"><a href="https://github.com/jpajak479/yt-live-notifier"><img src="https://raw.githubusercontent.com/jpajak479/yt-live-notifier/main/docs/screeny/pulpit.jpg" width="280" alt="YouTube Live Notifier dashboard"></a></td>
<td valign="top">

### [YouTube Live Notifier](https://github.com/jpajak479/yt-live-notifier)
Watches selected YouTube channels and sends a Telegram alert when one of them goes live.

`Python` `FastAPI` `PostgreSQL` `React` `TypeScript` `Docker`

<details>
<summary>More</summary>

- Two-step detection: the channel's live page first (no API quota), then one cheap YouTube Data API call to confirm.
- Exactly one alert per stream, also after restarts, thanks to unique keys in the database.
- A background worker checks the channels; a web panel manages channels, history and settings.
- The dashboard shows whether monitoring works, when channels were last checked and how fast each alert arrived.
- Runs with Docker Compose. The interface is in Polish.

[Repository](https://github.com/jpajak479/yt-live-notifier) · [Description in English](https://github.com/jpajak479/yt-live-notifier/blob/main/README.en.md)
</details>
</td>
</tr>
<tr>
<td width="300" valign="top"><a href="https://github.com/jpajak479/cieplo"><img src="https://raw.githubusercontent.com/jpajak479/cieplo/main/docs/screeny/przeglad.jpg" width="280" alt="ciepło. heat meter log overview"></a></td>
<td valign="top">

### [ciepło.](https://github.com/jpajak479/cieplo)
A log of heat meter readings with photos, consumption and cost.

`TypeScript` `React` `Node.js` `Express` `SQLite`

<details>
<summary>More</summary>

- Each reading has a photo of the meter; the app calculates consumption between readings and the daily average.
- Heating season summary, estimated cost and handling of meter resets.
- Charts of consumption and flow next to the daily outdoor temperature (Open-Meteo).
- Uploads accept only real images, checked by their content.
- Works on a phone. The interface is in Polish.

[Repository](https://github.com/jpajak479/cieplo) · [Description in English](https://github.com/jpajak479/cieplo/blob/main/README.en.md)
</details>
</td>
</tr>
</table>

## Technologies I've used in these projects
- **Languages:** Python, TypeScript, Kotlin
- **Frameworks and tools:** FastAPI, React, Node.js (Express), SQLite, PostgreSQL, Docker, Linux

## How I work
I use AI tools in my development workflow, particularly for analysis, implementation and testing. I review and verify
the results instead of treating generated output as automatically correct.

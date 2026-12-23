![Olanrewaju James Adeniran • Nigeria • Python and Godot](./profile.svg)

**[Projects](https://github.com/olalondon1?tab=projects)** &nbsp; · &nbsp; **[Packages](https://github.com/olalondon1?tab=packages)** &nbsp; · &nbsp; **[Stars](https://github.com/olalondon1?tab=stars)**

I’m a developer based in **Nigeria**. I build Python tools that schools and community groups can use offline, wherever they are. I also write branching stories in Godot.

**I’m open to remote work and collaborations worldwide.**

## How long was the internet actually down?

A router reports an outage from **09:00 to 09:30**. A second monitor reports **09:20 to 09:45**. Would you report 45 or 55 minutes of downtime?

**[Try the interactive demo →](https://olalondon1.github.io/outage-union/)** Move the second alert and watch the total change. No installation needed.

I built [Outage Union](https://github.com/olalondon1/outage-union) to catch that overlap. It reads CSV logs, accounts for time zones and reports downtime for each site. You can [try the sample data](https://github.com/olalondon1/outage-union#try-it) with Python alone.

## More tools for everyday decisions

| Question | Project |
| :--- | :--- |
| How much data can we use each day before renewal? | [Data Pace](https://github.com/olalondon1/data-pace) |
| Who borrowed the lab projector, and when is it due? | [Kit Ledger](https://github.com/olalondon1/kit-ledger) |
| Would a bigger rainwater tank keep the school garden watered? | [Rain Tank Log](https://github.com/olalondon1/rain-tank-log) |
| Which donated food should we send out first? | [Surplus Route](https://github.com/olalondon1/surplus-route) |
| Does this text colour have enough contrast for readers? | [Contrast Pair](https://github.com/olalondon1/contrast-pair) |

## A wedding that never happened

In [Eternal Hearts — Beyond Destiny](https://github.com/olalondon1/EternalHearts), a photograph changes who you meet on a rooftop. I’m building this branching story in **Godot** with **GDScript**, exploring how a game can remember a promise you kept or broke.

If you try one of my projects, open an issue in its repository and tell me what happened. I’m especially interested in cases my examples miss.

## GitHub Packages

All six tools are available as public Docker images for **Linux/AMD64**. Select a package to see its versions, or expand the installation commands below.

| Package | What it does |
| :--- | :--- |
| [Data Pace](https://github.com/users/olalondon1/packages/container/package/data-pace) | Forecast data usage and calculate a daily allowance that keeps a shared internet plan within its limit. |
| [Outage Union](https://github.com/users/olalondon1/packages/container/package/outage-union) | Merge overlapping outage reports across time zones to calculate downtime per site without double counting. |
| [Contrast Pair](https://github.com/users/olalondon1/packages/container/package/contrast-pair) | Check text and background colours against WCAG contrast thresholds and find a more readable alternative. |
| [Kit Ledger](https://github.com/users/olalondon1/packages/container/package/kit-ledger) | Track equipment loans, returns and overdue items offline in a local SQLite database. |
| [Surplus Route](https://github.com/users/olalondon1/packages/container/package/surplus-route) | Match food donations to requests by pickup zone and pack size, prioritising items closest to expiry. |
| [Rain Tank Log](https://github.com/users/olalondon1/packages/container/package/rain-tank-log) | Use daily rainfall and water demand to compare tank sizes, overflow and unmet irrigation needs. |

<details>
<summary><strong>Install with Docker and run a sample</strong></summary>

With Docker running, copy the line for the tool you want. On Apple silicon, these images require AMD64 emulation.

```sh
docker pull --platform linux/amd64 ghcr.io/olalondon1/data-pace:latest
docker pull --platform linux/amd64 ghcr.io/olalondon1/outage-union:latest
docker pull --platform linux/amd64 ghcr.io/olalondon1/contrast-pair:latest
docker pull --platform linux/amd64 ghcr.io/olalondon1/kit-ledger:latest
docker pull --platform linux/amd64 ghcr.io/olalondon1/surplus-route:latest
docker pull --platform linux/amd64 ghcr.io/olalondon1/rain-tank-log:latest
```

Try **Outage Union** with the sample CSV included in the image. The two outages at the Lab site total 50 minutes.

```sh
docker run --rm --platform linux/amd64 ghcr.io/olalondon1/outage-union:latest /opt/tool/example.csv
```

For **Kit Ledger**, mount a writable directory and point `--db` to a file there so your loan records survive container removal.

</details>

## Curated GitHub Stars

- **[Python Development](https://github.com/stars/olalondon1/lists/python-development)** — Test Python code with pytest, format it with Ruff, design terminal output with Rich and analyse colours with ColorAide.
- **[Godot Engine & Testing](https://github.com/stars/olalondon1/lists/godot-engine-testing)** — Explore the official Godot engine, documentation and demos, then test game logic with GUT.
- **[Game Design & Development](https://github.com/stars/olalondon1/lists/game-design-development)** — Build branching dialogue with Dialogic, animate sprites in Aseprite and prototype games with pygame-ce.
- **[Data Analysis & Visualization](https://github.com/stars/olalondon1/lists/data-analysis-visualization)** — Prepare CSV files with csvkit, explore SQLite databases with Datasette and analyse networks with NetworkX.
- **[Developer Resources](https://github.com/stars/olalondon1/lists/developer-resources)** — Browse curated collections of public APIs, self-hosted software and system administration references.

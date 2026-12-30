### Hi, I'm Caleb 👋

Principal Software Engineer with 10+ years in systems design and architecture: insights and check-fraud products that banks offer their business customers, the partner integrations that brought them to new banking platforms, and a move of petabytes of telemetry between datacenters with no downtime.

**I practice agent-first development.** Coding agents write and test the code. I start from the customer's problem, decide what's worth building, design how it fits together, and build what keeps the agents' work safe and secure: every change reviewed before it merges, checks that prove it works before it ships, and credentials that never leave the keychain. Most of what's linked below was built this way.

[calebpiekstra.com](https://calebpiekstra.com) · [LinkedIn](https://www.linkedin.com/in/calebpiekstra/)

- 😄 Pronouns: he/him/his
- ⚡ Fun fact: I make latte art with my espresso every morning

## Projects

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/twapp-dark.gif">
  <img alt="twapp, shown with made-up sessions: an overview of every agent session and what each needs, a session asking to run tests, a decision waiting on an answer, and a session waiting on a partner's support case" src="assets/twapp-light.gif">
</picture>

- [**twapp**](https://github.com/piekstra/twapp): the macOS app I run my coding agents in. Claude Code, Codex and Antigravity sessions side by side, each with a live summary of what it's doing, the approvals and decisions it needs from me, and what it's waiting on outside itself.

[![Pixoo Design Library: animated pixel-art clock faces and scenes for the Divoom Pixoo 64](assets/pixoo-design-library.gif)](https://briochepixels.com/)

- [**Brioche Pixels**](https://briochepixels.com/): animated pixel-art clock faces and scenes for the Divoom Pixoo 64, each with an art version without the clock and an 8-bit tune of its own

[![Own Your Health, shown with an invented household: the home screen's list of what to do now, a bill that asks for more than the claims say and what to say on the call, how a hospital visit's price came down to what is owed, and a potassium result above the lab's range](assets/own-your-health.gif)](https://own-your-health.github.io/app/?demo)

- [**Own Your Health**](https://own-your-health.github.io/app/?demo): a household's health records in one app: what is due, which bills don't match their claims, and lab results against their ranges. The records stay in the household's own Google Drive, and the app has no server of its own. The demo is an invented household.
- [**own-your-health/app**](https://github.com/own-your-health/app): the source

[![Huishouden, shown with an invented household: today's bills and appointments, the shared calendar, groceries ticked off at the store, a baby's feed logged with one tap, and the month's spending by category](assets/huishouden.gif)](https://huishouden-piekstra.web.app/tour/)

- [**Huishouden**](https://huishouden-piekstra.web.app/tour/): household apps on one installable site: tasks, groceries, home, bills, spending, pets, baby, health and cars, with one calendar and to-do list across them. Free for any household, in English, Spanish and Dutch. On GitHub: [huishouden](https://github.com/huishouden)

<a href="https://money-toolbelt.github.io/tax-portal/"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/tax-portal-dark.gif">
  <img alt="Tax workspace, shown with an invented household: the year's estimated refund, income by kind, trading gains by month, two made-up small businesses on Schedule C, and one rule's explanation with its citation" src="assets/tax-portal-light.gif">
</picture></a>

- [**Tax workspace**](https://money-toolbelt.github.io/tax-portal/): a household's tax estimate for the year, worked out in the browser by a Rust engine compiled to WebAssembly: the refund or what is owed, wages, trading gains, small businesses and rentals, each figure with the rule behind it and its citation. The data stays in the household's own Google Drive, and there is no server. The link opens a demo with an invented household, no sign-in. On GitHub: [tax-portal](https://github.com/money-toolbelt/tax-portal), [tax-engine](https://github.com/money-toolbelt/tax-engine) and [tax-collector](https://github.com/money-toolbelt/tax-collector), part of [Money Toolbelt](https://github.com/money-toolbelt)

[![Story Shelf, shown with made-up books: a wooden shelf of box sets, the Moss the Badger box opening to its six covers, and Moss and the Lost Bell lifting off the shelf, opening and turning its pages](assets/story-shelf.gif)](https://storybook-kit.github.io/story-shelf/)

- [**Story Shelf**](https://storybook-kit.github.io/story-shelf/): a family picture-book library you can install. Take a book off a warm wooden shelf and read it page by page. A family's own books stay in its Google Drive and open only for the readers they are shared with. The link opens a demo with made-up books, no sign-in. On GitHub: [story-shelf](https://github.com/storybook-kit/story-shelf), part of [Storybook Kit](https://github.com/storybook-kit)

[![takeout-photo-search, shown with a made-up photo library: indexing a Takeout export, the people in it, a search by caption, a search by person and town, and copying every snowy photo out of the zips](assets/takeout-photo-search.gif)](https://github.com/piekstra/takeout-photo-search)

- [**takeout-photo-search**](https://github.com/piekstra/takeout-photo-search): `tps` turns a Google Photos Takeout export, on disk or in Google Drive, into a local index you can search by words, date, place, person and album, and by what is seen, said and heard. It reads only the bytes it needs out of the zips, and nothing leaves the machine. The recording uses a made-up library.

## Organizations

- [**Open CLI Collective**](https://github.com/open-cli-collective): command-line tools and MCP servers for everyday services (Google, Slack, Atlassian, code review). I co-maintain it and started its Slack, Jira, New Relic and Gmail CLIs.
- [**Own Your Health**](https://github.com/own-your-health): command-line tools that get a household's health records out of patient portals, insurers and labs into its own Google Drive, and a web app that reads them
- [**Storybook Kit**](https://github.com/storybook-kit): tools for making illustrated picture books, from the words to the printed book: lettering set on paintings, picture-book art drawn in code, print-file checks against a printer's spec, and a family library app to read them in
- [**Huishouden**](https://github.com/huishouden): installable household apps (spending, tasks, baby) on one shared kit
- [**Money Toolbelt**](https://github.com/money-toolbelt): unofficial command-line tools for banks, brokerages, lenders and payroll: balances, statements, tax forms and trades, with `--json` for agents
- [**Property Toolbelt**](https://github.com/property-toolbelt): unofficial command-line tools for the places you live, rent or own: HOA portals, county property records, rental management and home insurance
- [**Utilities Toolbelt**](https://github.com/utilities-toolbelt): unofficial command-line tools for household utilities: electric, internet, water and sewer bills, usage and payments
- [**Mine Your Business**](https://github.com/mine-your-business): API clients and serverless tools for crypto and personal finance

## Languages

Mostly Rust, TypeScript, C# (.NET) and Python; Java and Kotlin before that.

## License

Copyright (C) 2026 Caleb Piekstra. Licensed under the GNU Affero General Public
License, version 3 only (AGPL-3.0-only); see [LICENSE](LICENSE).

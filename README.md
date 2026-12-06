# OpenDiving

**A dive log built to outlive every vendor. Your dives, your data — vendor exports in, open
formats out, everything in one click. Yours to self-host, and this repository is the install.**

OpenDiving is an open-source logbook for scuba divers, recreational and technical: log dives with
multi-tank gas mixtures, import them straight from your dive computer's export files — full
depth/temperature/tank-pressure profile, the heart rate where the computer measured one, deco
ceiling, the readouts the computer itself computed and dive events included — group them into trips,
and keep your gear service history and c-cards in one place.

Cloud dive logs come and go — Movescount, Deepblu, Diveboard — and when they go, years of dive
history go with them. OpenDiving is built on a different premise: the app is AGPL-licensed, every
dive-computer file you upload to a dive is kept with it, downloadable at any time, and one click
takes everything out in open formats. Self-hosting is what turns that from a promise into a
guarantee — the whole stack is yours to run, on your own machine and your own Postgres, so no
shutdown, acquisition, or paywall can ever take your logbook with it.

**One instance is run by the project itself: [opendiving.app](https://opendiving.app), a closed beta
with a waitlist.** It is the same code at the same release as an install from this repository — the
difference is only who operates it, and running your own copy is still the version of this with
nobody to trust but yourself.

![Home](docs/screenshots/home.png)

## Install

One command, a domain, and a mail relay.

```bash
mkdir opendiving && cd opendiving
curl -LO https://github.com/opendiving/opendiving/releases/latest/download/install.sh
less install.sh       # it is about to write your .env
bash install.sh
```

It checks Docker, fetches the bundle, generates the secrets, asks for the few values only you know,
and stops — leaving you a `.env` and the `docker compose up -d` to run. Four commands and an editor
do the same thing by hand: [install guide](docs/install.md).

Point your domain's DNS record at the machine **before** starting the stack — the bundled Caddy asks
Let's Encrypt for a certificate as it starts, and it can only get one for a name that already
resolves. Then open `https://your-domain`, press **Sign In**, ask for a link, and the first account
to sign in is yours — it carries the operator's rights. A new install is invite-only, so everybody
after you gets in by an invitation, sent to their address from the Admin section or handed over as
a member's connect link and its QR code; `REGISTRATION_MODE=open` is the other setting, and the
[configuration guide](docs/configuration.md#who-may-create-an-account) has both.

That is the whole product: the web app, the API and its worker, PostgreSQL, Redis, and Caddy
terminating TLS with a certificate it fetches itself — plus, once you switch it on, a renderer that
draws the maps behind the dive and trip cards and at the head of a dive's, a trip's and a dive site's page. Nothing is built — every image is pulled,
prebuilt for **amd64 and arm64**, so a Raspberry Pi runs the same bytes as a VPS. Migrations apply
themselves on startup, so an upgrade is `docker compose pull && docker compose up -d`. A backup is
two artifacts: a `pg_dump` and a copy of the uploaded files, which are on a volume beside the stack
unless you point the API at an object store instead.

**[Read the install guide first](docs/install.md)** if you'd rather know what you're getting into —
what you need, what the six values are, and what each container does.

| Guide                                              |                                                |
| -------------------------------------------------- | ---------------------------------------------- |
| [Install](docs/install.md)                         | The script, the four commands, what you need   |
| [Configuration](docs/configuration.md)             | Every setting, grouped — and which six matter  |
| [Reverse proxy](docs/reverse-proxy.md)             | Bring your own, or run on a LAN with no domain |
| [Backup & restore](docs/backup-restore.md)         | The dump, the uploaded files, and the drill    |
| [Upgrade](docs/upgrade.md)                         | Pull, up, any step a release names, downgrades |
| [Troubleshooting](docs/troubleshooting.md)         | Certificates, mail, rate limits, starting over |
| [API access](docs/api-access.md)                   | Keys, MCP connections, and the schema          |

## Features

- **Dive logging** — times, depths, duration, water and air temperature, visibility, water type,
  altitude, current, waves, weather, weight, notes, and any number of gas mixtures (O₂/He,
  start/end pressures) per dive, with whether you went in from the shore, a pier, a pool or a boat
  and the boat's name. Say what kind of dive it was, from open circuit to freediving, rate it out
  of five and tag it in your own words — tag it `survey` when you recorded every species you could
  identify, the spelling other readers of your log look for; the dive list filters by tag or type
  and sorts by rating, and Settings renames or deletes a tag. A dive can span multiple dive sites,
  in order, because drift dives happen.
- **Technical diving** — trimix and nitrox mixes get derived gas names and per-mix **MOD** at your
  ppO₂ limit, plus END/EAD; the profile chart shades the **deco ceiling**, plots the computer's own
  **NDL, TTS, ppO₂, CNS and gradient factors**, draws the **heart rate** it measured in a row of its
  own — the profile card states its maximum and average — and marks dive events; each recording
  says the mode it ran in and the **decompression model** behind those numbers; **CNS/OTU** oxygen
  exposure and surface pressure are kept from imports, per-cylinder ppO₂ limits and gas roles
  included.
- **Dive-computer import** — upload one dive's file in any format **Logbook import** below reads
  and the form pre-fills itself, while a file holding several dives, or one file carrying two
  computers' records of a dive, goes through that import instead. Each file lands on a
  **recording**, one per device that recorded the dive: two computers on one dive are two
  recordings, and one computer's JSON beside its FIT is two files of one recording, each filling
  what the other left blank. The account keeps its dive computers in an order, set in Settings or
  in the iOS app, and when a second computer's recording joins a dive, the one higher in it is
  shown by default. Every file you upload stays with the recording it came from and can be
  re-downloaded any time, and the per-sample profile is extracted and charted per recording, with a
  switcher when a dive has more than one. A computer that logged one dive in several pieces leaves
  several dives, and **Merge** folds them back into one in a single step; a dive's page suggests
  the merge where its pieces lie close together in time.
- **Air consumption** — SAC and RMV derived automatically, including a per-tank breakdown across
  recorded gas switches, with a consumption trend on the Home page.
- **Trips and species** — group dives into a liveaboard or a holiday week; track what you saw, with
  how many you counted or a band — few, many, abundant — and a note on each.
- **Dive sites** — the Sites section is one map and one search over your own sites and every
  [OpenDiving Commons](https://github.com/opendiving/opendiving-commons) site, listing the nearest
  to the map's centre first. Type a name and it finds sites, typos and accents forgiven, and places
  too: pick Dahab and the map moves there, with the sites nearby. *Your sites* narrows it to your
  own sites and the Commons sites you use, sorted by name, by dives or by the last dive and filtered
  by a tag in the browser, and the dive form's site field opens the same finder, on the web and in
  the iOS app. A site keeps the other names it goes by, the depths it is dived at, its water, its
  altitude and how you get in, and on a Commons site its OpenStreetMap or Wikidata entry. The
  Commons is an open pool of real dive sites that comes with the app; a Commons site is one shared
  record, and your notes and tags on it stay yours. A site's page sums up your dives there — how
  many, the last and the deepest, the species you saw and your average rating — beside every dive
  logged at it, and a dive logged there starts from its water, altitude and entry. Divers propose
  new sites and corrections on the project's own instance,
  where a reviewer accepts them; every other install carries a
  [read-only copy](docs/configuration.md#opendiving-commons).
- **Gear tracking** — equipment with per-item dive counts and dive time, groupable into sets you
  attach to a dive in one click; a cylinder records its volume, working pressure and material once,
  and a dive's tank links it. Plus service schedules by months, dives or hours of diving, with
  due-soon reminders on the Home page and by email.
- **Certifications** — photos of your c-cards on hand at the dive shop, without digging out the
  plastic, and an email when a card or one of your insurance policies comes within 90 days of
  expiring, and again when it does.
- **Check-in** — the details a dive shop asks for at the desk, kept once: a portrait cropped like a
  passport photo, date of birth, phone, the email you choose to give out, which need not be the one
  you sign in with, your emergency contacts in the order to call them, and your insurance policies.
  One page gathers them with your c-cards, dive count, max depth and last dive, and prints — your
  browser's save-as-PDF is the copy for a desk with no signal — or shares as a link and a QR code
  the desk opens on its own phone, for a day or until you revoke it.
- **Contacts** — the dive centers, shops, schools, clubs and places you stayed, each kept once and
  picked from a list rather than typed again: for a dive, a course, a c-card, a gear service or a
  part of a trip. Type a name and dive centers, shops and clubs from OpenStreetMap that the app
  ships with are offered after your own contacts; picking one makes it a contact of yours with its
  phone, email, website, address and position filled in. A UDDF file's dive bases, shops and
  accommodation arrive as contacts.
- **People** — who you dived, travelled and trained with: buddies, guides, instructors, fellow
  students, whoever came along. Each is kept once and picked from a list, with the role they had on
  that dive, trip or course, and a course's or a c-card's instructor is one of them. Connect one to
  their account on the same instance by following their connect link or scanning its QR code, and
  each of you sees the other's name, username and picture; they are told, and find you under
  *Added you* on their People. A UDDF or
  Subsurface file's buddies and dive guides arrive as people.
- **Custom properties** — whatever a record has no field for, as your own keys and values: a dive
  computer's firmware and serial, a trip's booking reference, a site's mooring buoy. Dives, dive
  sites, trips, courses, gear and gear sets, people, contacts and c-cards each carry them in the
  order you wrote them, edited in the record's form and listed under its details. They travel with
  the record through the API and the DiveJSON export, and an import brings them back.
- **Full export** — one click takes _everything_ out in open formats: a
  **[DiveJSON](https://divejson.org)** document — the open dive-log interchange format this
  project publishes and implements — a **UDDF** document other programs import, a **CSV** for a
  spreadsheet, or a complete archive carrying all three, your unfinished dive drafts, every
  dive-computer file you uploaded, every c-card image you stored, and your profile picture and
  portrait. A data-ownership log without an exit door is a contradiction.
- **Logbook import** — and the door swings both ways: bring a whole logbook in from a **DiveJSON**
  document, a full archive, a **UDDF** file, a Subsurface **`.ssrf`**, a **FIT** file, a **Suunto
  app JSON** export, a **Shearwater Cloud** database export holding every dive of the account or its
  XML export of one dive, a **Suunto DM5 XML** export, or a zip of any of them — any number of files
  at once, in any mix, so a watch's whole folder of exports arrives in one go. A computer's two
  exports of one dive become one dive with both files, and a file converted from another format that
  is one dive is kept on the dive it becomes; a logbook of several dives, or a DiveJSON document,
  arrives without its file. The files go up once and the import waits on the server, a day by
  default and [as long as the instance sets](docs/configuration.md#imports), so one started on one
  device can be finished on another; an account finishes one such import before it starts the next.
  The review is the dives as cards, on whichever device opens it — what is new, and what changes on
  a dive you already have — with any file that could not be read listed first, and nothing is
  written until you import. An upload can instead be applied in the one request, with no review:
  it never waits, holds no file, and is how the iOS app imports what it downloads from a dive
  computer and how a tool with an [API key](docs/api-access.md#importing-dives) brings dives in.
  Each import's review stays as history, thirty days by default and just as
  configurable, with a log of what its files did not record, what the import worked out, and which
  of the dive's values it left out. Records you already have are matched rather than duplicated, so
  a file of a dive you merged adds no dive; a record you deleted and import again is added as a new
  one, and the full archive restores the files it carries too. An exit door you cannot walk back
  through is only half of owning your data.
- **Year in review** — each January, an email with the year before in figures: dives and time
  underwater, the deepest and longest, dive sites, and species with the ones you saw for the first
  time.
- **Passwordless sign-in** — email magic links, a six-digit code, passkeys, or Google. No passwords
  stored, ever.
- **Dark mode and responsive** — works on the boat, in the dive shop, and on your desk.
- **Installs like an app** — add it to a phone's home screen from the browser's install or share
  menu (on iOS 16.4 and later, Safari's Share → Add to Home Screen), and it opens in its own window
  on your Home page.

|                                                                                                        |                                                                                                                                                                                           |
| ------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ![A dive, with the profile charted from its dive-computer recording](docs/screenshots/dive-detail.png) | ![A gear item with its service schedule and history](docs/screenshots/gear-item.png)<br>![A dive site on the map, with every dive logged there beside it](docs/screenshots/dive-site.png) |

## Planned

Roughly in priority order — contributions welcome:

- **More importers** — a new format is a reader in the
  [`divejson`](https://github.com/divejson/divejson-py) package, which reads every export the dive
  form and logbook import take. The iOS app downloads straight from a dive computer over Bluetooth,
  through [libdivecomputer](https://www.libdivecomputer.org/), and the server keeps each dive's
  original bytes on its recording, within the size any dive-computer file is held to, and reads
  them with `divejson-raw`, from [`divejson-c`](https://github.com/divejson/divejson-c), DiveJSON's
  C implementation — so a computer not read yet is a contribution to libdivecomputer or to that
  repository. An original the app downloaded before it began tagging each one with the computer it
  came from is read too, the server having labelled each from the computer its recording names.
- **Statistics** — depth and time records, dives per year.
- **Sharing** — a public link to a dive or a trip.
- **iOS companion app** — in development: a client of your own server, with your logbook and
  certification cards, dives logged with or without signal, and dive-computer files shared to it,
  each uploaded as it arrives and reviewed before anything is written. Or it downloads from the
  computer over Bluetooth by itself: once a computer is paired, its new dives are downloaded each
  time it connects, even with the phone locked, and imported without a review, and a notification
  the phone makes tells you they are there. It is built for the Shearwater Perdix 3 and the Suunto
  Ocean, whose support is experimental, with every other computer untried, and it needs a server
  released after v0.7.0. Gear with
  its sets and service, certifications with their card images, courses, people and contacts are
  added, edited and deleted on the phone too, with or without signal, beside a list of your dive
  sites and the aquatic life you have logged. Nothing is in the App Store yet.

## How it compares

Honest answers to "why not X":

- **[Subsurface](https://subsurface-divelog.org/)** — the open-source reference, with unmatched
  dive-computer support and a full deco planner. It's desktop-first, with no web app or
  self-hostable server; OpenDiving is the server-shaped complement — a modern web UI on your own
  box, API-first, reachable from any browser. Use Subsurface to download over a cable, then bring
  its `.ssrf` in whole, so both can hold the same log; over Bluetooth, the iOS app downloads a
  paired computer's new dives straight into OpenDiving by itself, each time the computer connects.
- **[Submersion](https://submersion.app/) / [Bubbletrail](https://bubbletrail.app/)** — excellent
  newer open-source _apps_: local-first, on-device databases, Bluetooth downloads. OpenDiving is the
  household-server alternative: one instance, every browser and family member, one backup, an API —
  and its iOS app's Bluetooth downloads land on that server by themselves, rather than in a database
  on the phone.
- **Vendor clouds (Shearwater, Garmin, Suunto, Oceanic+)** — where dives are born, not where they
  should live. OpenDiving reads their exports, and a file you upload to a dive stays with it
  forever, so switching computers never splits your history.

## What is in this repository

The install, and the documentation for running it. Three files —
[`docker-compose.yml`](docker-compose.yml), [`Caddyfile`](Caddyfile) and
[`example.env`](example.env) — plus [`install.sh`](install.sh), which fetches them and writes the
`.env`, plus [`docs/`](docs/). Every release publishes all four as assets, which is what the `curl`
line above fetches, and a release here is the product's release: the version that both images are
tagged with, verified to exist for both architectures before the notes are ever written.

`scripts/` and `.github/workflows/` hold the release machinery — what picks the one version all
three repositories are tagged with, and the single dispatch that cuts the release across them. It is
machinery rather than anything an install downloads.

The application itself lives next door:

|                                                                |                                                       |
| -------------------------------------------------------------- | ----------------------------------------------------- |
| [opendiving-api](https://github.com/opendiving/opendiving-api) | FastAPI backend — Postgres, Redis, dive-file parsing  |
| [opendiving-web](https://github.com/opendiving/opendiving-web) | Next.js web app                                       |
| [opendiving-ios](https://github.com/opendiving/opendiving-ios) | SwiftUI app (in development, not in the App Store)    |

Each carries its own `CONTRIBUTING.md` with its setup, its checks and its house rules, and its own
`DECISIONS.md` recording the non-obvious choices already made. Working on the app means working in
one of those; this repository is where the two of them become something you can install.

## Contributing

Issues and pull requests are welcome — a typo in the install guide as much as a new importer. Open
an issue first for anything large, so the shape can be agreed before the work.
[CONTRIBUTING.md](CONTRIBUTING.md) is the rest of it: what a change here looks like, how to verify a
change to the bundle locally without a release existing, and how a release is cut.

An issue about **installing, upgrading, backing up or configuring** an instance belongs here. A bug
in the app itself belongs in `opendiving-api` or `opendiving-web`; if you can't tell which, open it
here and it will be moved. Security problems go through [SECURITY.md](SECURITY.md) rather than the
issue tracker. Everyone taking part is covered by the
[Code of Conduct](CODE_OF_CONDUCT.md).

Questions, ideas and show-and-tell go in
[Discussions](https://github.com/opendiving/opendiving/discussions), which cover the whole project —
this repository, the API and the web app alike.

## License

[AGPL-3.0](LICENSE). In short: run it, change it, self-host it freely — but if you offer a modified
version as a service, you share your changes. Nobody gets to take this closed-source and lock
divers' data away.

The api image also carries `divejson-raw`, which links libdivecomputer, licensed LGPL-2.1-or-later;
that licence, and a notice naming the libdivecomputer source it was built from, are in the image
under `/usr/share/licenses/divejson-c/`.

It carries the records of OpenDiving Commons and the listings of dive centers, shops and clubs too,
and the AGPL does not cover them: each is a database under the
[Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/), with the notice naming
its sources inside the file, `/code/app/data/commons_dive_sites.geojson` and
`/code/app/data/listings.json`.

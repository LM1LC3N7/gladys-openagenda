# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-08

### Changed

- Trademark notice for OpenAgenda (no logo: the terms of use grant no licence on its marks and logos)

## [0.1.2] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.1] - 2026-11-14

### Added

- OpenAgenda agendas as Gladys calendars (`type: calendar`): each user enables
  the integration in "My calendars" and lists up to 10 agendas (link, short
  name or number), optionally a city; one private calendar per agenda, its
  published events from yesterday to the horizon (60 days by default), one
  Gladys event per timing, in the user's language.
- Read from the official API v2 with the administrator's free public key
  (`key` header, never logged nor kept in /data; a secret key is refused),
  once per refresh interval (6 h by default, 2 h at least), all pages in a
  row, 2 s apart; a restart, a reconnection or a toggle republish the last read
  kept in /data instead of reading again.
- The data licence, event by event (`rights`): licensor, licence and date of
  the last update in each event, the licences and sources seen in each
  calendar, listed agenda by agenda by the "Test the key" button.
- Cancelled and postponed events left out; "Full:" and "Online:" marked; an
  event gone from the agenda is pruned at the next read; a read cut short pushes
  nothing.
- A refused key (401/403 on the agendas list) stops every automatic request,
  across restarts, until the key changes or the button succeeds; a 403 on one
  agenda is never a refused key. 429 and 5xx pause every request (Retry-After,
  bounded, kept in /data).
- At most 25 calendar writes a minute (the core takes 30), a Gladys 429 waited
  out; more than 500 events cut into disjoint sub-windows.
- Review r1: an event seen twice counts once (a cursor served again ends the
  list); a calendar Gladys did not take whole is sent again from the last read
  (5, 15, 30 min, then hourly); /data written under 16 MB with each event's texts
  once (read up to 32 MB); an agenda not found waits the interval, other
  failures 5, 15, 30 min, 1 h, then the interval; an unreadable city reads
  nothing; HTML tags, entities and bidi characters cleaned; 429 in a row
  lengthen the pause; a read that changes nothing writes nothing; yesterday's
  events read on their own when the cap stops the pages early.
- Review r2: a calendar Gladys did not take stays due on its own until it goes
  through (another agenda pushed meanwhile no longer clears it), and is never
  taken as sent half-way; an empty page announcing more, or a cursor served
  again, is a read cut short; only real HTML tags removed ("< 12 ans" kept);
  the /data bound warning once per crossing; status text of the retries.
- Review r3: an empty page with a cursor ends the list when the API gave
  `total` and every event came; tests for the retry steps, one retry timer, a
  user leaving while a calendar is due and a failed calendar delete.
- `countries: ["FR", "BE", "CH", "LU"]` in the manifest (Gladys 5.3.0 or later).

[Unreleased]: https://github.com/LM1LC3N7/gladys-openagenda/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-openagenda/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-openagenda/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-openagenda/releases/tag/v0.1.1

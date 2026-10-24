# Authors & Credits

## Original game

Olympia was created by **Rich Skrenta** (Copyright 1993 — the original sources
are public domain). The engine in this repository is **TAG** ("The Age of
Gods"), the largest of the four Olympia play-by-mail strategy game engines — it
extends the base game with artifacts, religion, quests, hero skills, effects,
mining, ranger skills, and ship crafting, and adds nations, scenarios, and a win
condition. TAG's rules are by **Scott R. Turner** (*Olympia: The Age of Gods*,
Copyright 1998; see `doc/r.texi`). It shares the Olympia core with G1–G3; whether
it forked from G3 or from an earlier base is not established.

## Modernization & maintenance

- **Michael Henderson** <mdhender@mdhender.com> — standalone TAG extraction,
  CMake build, golden-test harness, and the C11/64-bit modernization effort.

## AI assistants

The modernization work (warning-ladder phases, prototype conversion, golden
harness, documentation) was carried out with help from AI coding assistants:

- **Amp** (Sourcegraph) — <https://ampcode.com>
- **Claude** (Anthropic) — <https://www.anthropic.com>

All AI-assisted changes were reviewed and accepted by the human maintainer, and
were held to the project's golden-output contract (see [CLAUDE.md](CLAUDE.md)).

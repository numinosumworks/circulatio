<p align="center">
  <img src="https://raw.githubusercontent.com/numinosumworks/branding/main/social/banner.png" alt="Numinosum Works: software with a shadow" width="100%">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/numinosumworks/branding/main/works/circulatio-disc.svg" alt="Circulatio mandala: three machines on one circle, one of them at rest" width="160">
</p>

# Circulatio

Safe restarts for a homelab cluster, built for AI agents to install, run and repair. Written in [Blood](https://blood-lang.org).

> **Status: planned.** The [design](docs/design.md) is a proposal that is not approved yet, and there is no code. The projects that are already in development come first.

## What it will do

Linux updates often need a restart. Circulatio restarts the machines of your cluster one at a time. It moves the apps away first, and goes on to the next machine only when it has checked that everything works again.

If something is wrong, it stops, leaves the other machines alone and says why. An agent can ask for a restart, but can never skip a check.

## Who it is for

One person with a home cluster of two or more machines, and an AI agent that looks after them.

## Limits

- **Not useful on one machine.** There is nowhere to move the apps, so they go down during a restart.
- **It does not install updates.** It only does the restart that an update needs.
- **Apps with data on one machine** are down while that machine restarts.
- **For homelabs only.** It is not meant for production or for large companies.
- **Blood is in early pre-alpha** and changes often.

## Documents

| Document | What it holds |
|---|---|
| [Design](docs/design.md) | What Circulatio should do, how it works and what is still open |
| [Decisions](docs/adr/README.md) | Important choices and why they were made |
| [Rules](RULES.md) | The rules this project follows, and its exceptions |
| [AGENTS.md](AGENTS.md) | Instructions for agents working on this project |

## The name

*Circulatio* is the step in alchemy where the same substance goes round and round until it is pure. Carl Jung wrote about it as an image of inner change. *Circulatio sanguinis* is also the Latin name for the circulation of the blood: it goes round, and the body keeps working.

Circulatio is one of the Numinosum Works projects for homelabs, with [Tinctura](https://github.com/numinosumworks/tinctura), [Nekyia](https://github.com/numinosumworks/nekyia), [Sigillum](https://github.com/numinosumworks/sigillum), [Rosarium](https://github.com/numinosumworks/rosarium), [Vas](https://github.com/numinosumworks/vas) and [Draconis](https://github.com/numinosumworks/draconis). Each one works on its own.

## Licence

[Apache-2.0](LICENSE)

Questions: [hello@numinosum.works](mailto:hello@numinosum.works)

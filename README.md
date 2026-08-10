# topo-jobs

A topo for your job search. It maps the terrain — you pick the route.

A tool that collects job postings from public ATS APIs, filters them with
your own rules, and scores the rest with an LLM.

**Status: designing.** No code yet.

## How it works

```
company list → collect → rule filter → group duplicates → LLM match → score
```

Rules handle what's clearly a no. Only the ambiguous ones reach the LLM, which keeps token cost down.

## Two ways to run it

Run it once from the terminal, or leave it running on your own machine or
server: it collects on a schedule and answers queries over MCP, so you can ask
an assistant "anything worth looking at today?" instead of running a command.
Both entry points do the same things.

## It's a tool, not a service

You bring your own API key, your own database, your own profile and rules.
Nothing is hosted.

## Sources

Public ATS APIs only — Greenhouse, Lever, and similar. No scraping of sites
whose terms prohibit it.

## Docs

- [Design](docs/design.md)
- [Decisions](docs/adr/)
- [Backlog](docs/backlog.md)
- [Contributing](CONTRIBUTING.md)

## License

MIT

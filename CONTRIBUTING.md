# Contributing

Thanks for looking. This project is early, so the rules are short.

## Keep private things out

Read this first. This repo is public, and git history is hard to clean once
something lands in it.

Check before you commit. This applies to commit messages too, not just files.

- Real names, emails, or account names
- Full home paths (`/Users/{name}/...` — use `~/` instead)
- Real API keys or tokens
- Anything that points to a specific person or company
- Anything you'd not want a stranger to read

If something slipped through, say so in the issue tracker rather than force
pushing over it. If it was a credential, revoke it first — removing it from
history doesn't help if someone already cloned the repo.

---

## What you can work on

### Adding a new job source

This is the most useful thing you can add. Check three things first:

1. Does it have a public API or public endpoint?
2. Does its `robots.txt` allow it?
3. Do its terms of service allow automated collection?

If any answer is no, we can't add it. See [design.md](docs/design.md) for the
current list and the reasoning.

### Anything else

Bugs, ideas, and questions all go in issues.

For a bug, tell us how to see it happen. If you can, say which job board and
which posting.

---

## How to submit

### Pull requests

Small fixes (typos, docs, tests) — just open a PR.

Anything that changes how the tool behaves — please open an issue first. We
may have already tried it. If so, the reason is in [`docs/adr/`](docs/adr/).

**You don't need to write a design doc.** We keep design decisions in
[`docs/adr/`](docs/adr/), but the maintainer writes those. Talk it through in
an issue and we'll take care of the record.

### Commit messages

We follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
Read the spec if you want the full rules. Below is how we apply it here.

```
<type>: <description>

<body — optional>

<footer — optional>
```

#### Types

The spec only requires `feat` and `fix`. We also use these:

| Type | Use it for |
|---|---|
| `feat` | New behavior |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `refactor` | Code change that doesn't change behavior |
| `test` | Tests |
| `chore` | Build, config, dependencies |
| `ci` | CI setup |

Need one that isn't here? Open an issue. The spec allows any type, but we'd
rather keep the list short.

#### House rules

These are our choices, not spec requirements. The spec is looser than this.

- **Write in English.**
- **Lowercase the type** — `feat:`, not `Feat:`. The spec treats types as
  case-insensitive, but `commitlint` and similar tools default to lowercase.
  Staying lowercase means we can add that tooling later without rewriting
  history.
- **Use the imperative** — `add`, not `added`.
- **Keep the first line short.** No hard limit, but if it wraps in `git log`
  it's too long.
- **No trailing punctuation** on the first line — no `.`, `!`, or `?`.

The body is optional. When you write one, say **why**, not what — the diff
already shows what.

```
fix: keep postings that have no location field

Some job boards leave the location empty. The filter treated that as
"not a match" and dropped them. They now go to the LLM instead.
```

#### Breaking changes

Two ways, both from the spec. Either works.

```
feat!: drop support for the old config format
```

```
feat: switch to the new config format

BREAKING CHANGE: the old YAML keys are no longer read.
```

`BREAKING CHANGE` must be uppercase. That's the one thing the spec is strict
about.

#### Closing issues

Put it in the footer:

```
Fixes #123
```

GitHub also accepts `Fixes: #123` and uppercase forms. Any of them work — pick
one and stay consistent.

Keywords: `close`, `closes`, `closed`, `fix`, `fixes`, `fixed`, `resolve`,
`resolves`, `resolved`.

#### Scopes

The spec allows a scope — `feat(collector): add Lever adapter`. We don't use
them yet because the codebase has no clear modules. That will change.

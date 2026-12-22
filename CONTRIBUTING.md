# Contributing

Thanks for helping improve Awesome Bitwig MCP.

## Inclusion criteria

A project should:

- be a public repository or website with a Bitwig MCP server, bridge, or closely related MCP tool;
- actually connect to Bitwig (at least documented as functional); clearly mark it experimental or archived if so;
- document installation/configuration and supported Bitwig versions where known;
- state its license (or be marked "no license detected");
- be placed in the single best category; avoid duplicates.

Excluded: empty/placeholder repositories, documentation-only collections without a server, and paid-only closed tools without a public entry point.

## Entry format

Use one line per project, ordered alphabetically within each category:

```markdown
- [Name](https://github.com/owner/repo) - Concise factual description ending with a period (license; status/notes if relevant).
```

Guidelines:

- Describe what the project actually does, not marketing claims.
- Include transport/port, tool count, or Bitwig/API version only when documented.
- Use the license name from the repository metadata; write `no license detected` if none is present.
- Mark `archived` or `experimental` when relevant.
- Do not reorder or rename existing categories without an explanation in the pull request.

## Port notes

If a project's default localhost port collides with another listed project, mention it in its entry and add or update the `Port notes` section.

## In-depth reviews

In-depth reviews live under `reviews/` with one Markdown file per project. Follow the existing template: metadata (repository, language, license, transport, status), architecture, exact MCP tool list grouped by area, safety/verification behavior, limits and caveats, relevance to a shared Bitwig MCP profile, and sources. Reviews are source/documentation-based snapshots; record the review date and do not claim live validation unless it was actually performed. Update `reviews/README.md` and link the review from the root `README.md`.

## License

By contributing, you agree that your contributions are licensed under the repository's MIT license.

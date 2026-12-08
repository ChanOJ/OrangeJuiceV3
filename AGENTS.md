# OrangeJuiceV3: agent notes

Static archive of Orange Juice v3 (www.ojuice.net, 2000-11-20 to 2006-09, engines id3 / id3x).
Same approach and hosting as `~/Code/OrangeJuice99` (template: read its README first). GitHub
repo `ChanOJ/OrangeJuiceV3` (public), hostname `orangejuicev3.sauthier.family`, bunny storage
and pull zone `orangejuicev3`, Proton Pass item `OrangeJuiceV3-tofu-state-passphrase` (vault
`OldSites`). Context of the whole id3/id3x family: `~/Code/id3x/AGENTS.md`.
Shared rules of generated-site repositories (committed `site/`, `publish.sh`, checks, raw originals
kept out, never deploy by hand): skill `old-sites-orchestrator`.

## Hard rules

- Inputs come only from the shared raw store `~/Code/id3x/raw` (setting `RAW` in
  `scripts/statify.py`, or `$ID3X_RAW`), never from the NAS.
- Never publish `Id3.*` and `Poliris.*` DLLs. `private/` (notes, Wayback captures) is git-ignored.

## Layout

- `scripts/id3render/engine.py`: the id3 template engine (port of `id3/cgi/_f.asp`).
- `scripts/id3render/oj.py`: the OJ data macros over SQLite (port of `id3x/macros/oj/*.cs`),
  `redact()` strips private columns before any template sees them.
- `scripts/statify.py`: crawl, static names, link rewriting, forms, assets, search indexes.
- `docs/plan.md`: inventory, decisions, order of work; `docs/data-model.md`: what is rendered.

# Agent guidance

## Badge references

Before changing `fusion-style-badges.json`, consult the JSON snapshots in
`refrences/`.

- Start with `refrences/manifest.json` to locate packs by name, author, or source.
- Use the snapshots to verify supported badge fields, regex conventions, group
  structure, and established image URL patterns.
- Treat the files in `refrences/` as reference data, not generated output. Do not
  edit, rename, normalize, or regenerate them unless the source page is being
  refreshed intentionally.
- Prefer local snapshots over the live upstream URLs. Only fetch upstream data
  when explicitly checking for updates.
- Preserve each pack's original author and source attribution when using its
  data as guidance.

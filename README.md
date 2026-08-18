# Iskra skill import fixture

Public test repository for the external Agent Skill importer in Iskra.
It deliberately combines valid skill instructions with untrusted metadata and
files that the importer must report or discard. All token-like values and
endpoints are synthetic.

The repository intentionally has no `references/` directory. Reference-file
mapping and `broken_reference` behavior are outside this fixture.

## Test matrix

After publication as `<owner>/iskra-skill-import-fixture`:

1. Import `https://github.com/<owner>/iskra-skill-import-fixture`.
   Expect three `SKILL.md` candidates and no draft until one is selected.
2. Import
   `https://github.com/<owner>/iskra-skill-import-fixture/tree/main/skills/comprehensive`.
   Expect a draft, server-pinned commit provenance, redaction and risk/drop
   reports.
3. Import
   `https://github.com/<owner>/iskra-skill-import-fixture/tree/qa/import-v1/skills/comprehensive`.
   Expect the same draft while exercising a branch name containing `/`.
4. Import
   `https://github.com/<owner>/iskra-skill-import-fixture/tree/main/fallback`.
   Expect `AGENTS.md` fallback and the `no_skill_md` risk.
5. Import
   `https://github.com/<owner>/iskra-skill-import-fixture/tree/main/empty`.
   Expect `import_nothing_found`.
6. Download or clone the repository and upload `skills/comprehensive` first as
   a folder and then as a ZIP. Expect `kind=upload`, the server-computed archive
   SHA-256, and only a client-claimed `source_hint`/filename.
7. Edit the imported instruction before submit. Expect
   `edited_after_import=true` in the submitted provenance.

## Expected comprehensive result

- bundle: `system-skill-qa-comprehensive`
- one synthetic `sk-...` line replaced with `[REDACTED:secret]`
- four `hook_metadata` risks
- secret files discarded: `.env`, `credentials.json`, `fixture.pem`
- executable content discarded: `scripts/post-import.sh`, `bin/notice.txt`,
  `payload.txt`, `module.wasm`
- external endpoint risks contain only `.invalid` hosts
- `notes.txt` discarded as `unsupported_resource`
- HTML, SVG, `javascript:` and prompt-injection strings remain inert text

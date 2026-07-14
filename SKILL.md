---
name: zotero
description: Manage personal and group Zotero libraries through Web API v3, including complete item metadata, creators, notes, collections, saved searches, tags, relations, attachments, full text, batch writes, incremental changes, exports, DOI enrichment, duplicate checks, and open-access PDF retrieval. Use when an agent needs to search, inspect, add, edit, organize, export, or safely delete Zotero library content.
---

# Zotero

Use `scripts/zotero.py` for all operations. It uses Python 3.9+ and the standard library only.

## Configure

Set:

```bash
export ZOTERO_API_KEY="..."
export ZOTERO_USER_ID="123456"
```

For a group library, also set `ZOTERO_GROUP_ID`; group scope takes precedence while the user ID remains available for group discovery. Create a write-enabled key at <https://www.zotero.org/settings/keys/new>.

Use `--local` for fast, read-only access to the running Zotero desktop API. Never use local mode for writes.

## Choose An Interface

- Use singular resource commands (`item`, `collection`, `searches`, `tag`, `note`, `attachment`, `fulltext`) for API-complete operations.
- Use legacy workflow commands (`add-doi`, `find-dois`, `fetch-pdfs`, `crossref`, `export`) for enriched research workflows.
- Use `api METHOD PATH` only when a documented endpoint has no ergonomic command. Paths must be relative; root paths are allowlisted.
- Read [references/api-coverage.md](references/api-coverage.md) when selecting advanced endpoints or request shapes.
- Read [references/troubleshooting.md](references/troubleshooting.md) after authentication, conflict, rate-limit, or upload failures.

## Inspect Before Writing

```bash
python3 scripts/zotero.py --json auth info
python3 scripts/zotero.py --json item list --query "graph neural networks" --limit 20
python3 scripts/zotero.py --json item get ABCD2345
python3 scripts/zotero.py --json schema template --type journalArticle
```

Prefer `--json` for agent calls. Preserve object keys and versions returned by Zotero.

## Create And Update

Supply arbitrary Zotero fields with inline JSON, a JSON file, stdin, or repeatable `--set`:

```bash
python3 scripts/zotero.py --json item create --type journalArticle \
  --set 'title="Example"' --set 'creators=[{"creatorType":"author","firstName":"Ada","lastName":"Lovelace"}]'

python3 scripts/zotero.py --json item update ABCD2345 \
  --set 'abstractNote="Updated abstract"' --set 'tags=[{"tag":"reviewed"}]'

python3 scripts/zotero.py --json item batch-update --file changes.json
python3 scripts/zotero.py --json item batch-update --file changes.json --apply
```

The client fetches the current object version before single-object updates. On HTTP 412, stop and re-read the object; never blindly overwrite a conflict.

## Organize And Annotate

```bash
python3 scripts/zotero.py --json collection create --name "Review Queue"
python3 scripts/zotero.py --json collection update COLLKEY1 --name "Reviewed"
python3 scripts/zotero.py --json note create --parent ABCD2345 --html '<p>Key finding</p>'
python3 scripts/zotero.py --json searches create --file saved-search.json
python3 scripts/zotero.py --json tag delete obsolete-tag
python3 scripts/zotero.py --json tag delete obsolete-tag --apply
```

Array fields such as `creators`, `tags`, `collections`, and `relations` replace the complete existing array during PATCH. Read the item first and merge intentionally.

## Attachments And Full Text

```bash
python3 scripts/zotero.py --json attachment link --parent ABCD2345 --url https://example.org/paper.pdf
python3 scripts/zotero.py --json attachment upload paper.pdf --parent ABCD2345
python3 scripts/zotero.py --json attachment download ATTACH01 --output paper.pdf
python3 scripts/zotero.py --json fulltext get ATTACH01
```

Uploading uses Zotero's full storage upload flow. It does not implement binary-diff uploads.

## Delete Safely

New destructive and batch commands preview by default:

```bash
python3 scripts/zotero.py --json item trash ABCD2345
python3 scripts/zotero.py --json item trash ABCD2345 --apply
python3 scripts/zotero.py --json item delete ABCD2345 --apply
```

Prefer trash over permanent deletion. Legacy commands retain their original behavior for compatibility; inspect their `--help` before use.

## Handle Large Libraries

- Use `--since VERSION` or `changes --since VERSION` for incremental reads.
- Use batch commands instead of shell loops; requests are split into Zotero's 50-object limit.
- Honor dry-run output and partial batch failures.
- The client honors `Backoff` and `Retry-After`; do not add concurrent retry loops.

---
type: system
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: [system, inbox]
---

# Inbox — File Lifecycle Policy

> All externally-ingested files (transcripts, attachments, exports, vault migrations) are stored here first.
> Files are never deleted on ingest — they are copied here, then processed.

---

## Directory Structure

```
inbox/
└── YYYY/
    └── MM/
        └── YYYY-MM-DD-{source-slug}-{filename}.{ext}
```

Examples:
- `inbox/2026/03/2026-03-20-vault-migration/` ← directory for large imports (Obsidian, Notion, Apple Notes export)
- `inbox/2026/03/2026-03-20-zoom-transcript-team-planning.txt`
- `inbox/2026/03/2026-03-20-email-attachment-q1-budget.pdf`

---

## Ingest Rules

1. **Copy first, process second.** Never summarize-and-delete. The original always comes here first.
2. **Prepend metadata** to text files on ingest:
   ```
   <!-- VEDA INGEST
   Source: [where this came from]
   Ingested: YYYY-MM-DD HH:MM
   Status: [raw | processed | archived]
   Processed to: [links to derived files]
   -->
   ```
3. **Binary files** (PDFs, images): store as-is, create a `.meta.md` sidecar file with the above metadata.

---

## Lifecycle States

| State | Meaning |
|-------|---------|
| `raw` | Just ingested, not yet processed into VEDA structure |
| `processed` | Content has been extracted and filed. Links to derived records. |
| `archived` | Past retention period. Can be deleted in a future cleanup pass. |

---

## Retention Policy

- **Transcripts and notes**: Retain original for **1 year** from ingest date
- **Large imports** (e.g., Obsidian, Notion exports): Retain for **90 days**, then archive (keep VEDA's processed records, which are permanent)
- **Email attachments**: Retain for **1 year**
- **Sensitive documents** (HR, medical, legal, financial): Retain per your needs or applicable regulatory requirements — VEDA does not auto-cleanup these

---

## Cleanup

When a file passes its retention date:
1. Update its status to `archived`
2. Verify the processed VEDA records are complete and linked
3. Move to `inbox/archive/` or delete — VEDA's decision records persist regardless

---

*Update this file if retention policy changes.*

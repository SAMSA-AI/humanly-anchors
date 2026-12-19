# humanly-anchors

Daily anchors of the public Humanly register.

Once a day the Humanly backend appends one line to anchors.jsonl with the seq and entry_hash of the newest register entry. Every line is its own commit, so the history shows if a line was ever changed.

Line format: {"seq":42,"entry_hash":"<64 hex>","created_at":"2026-12-20T00:05:00.312Z"}

To recompute the register and compare these anchors yourself, see docs/verify-register.md in the Humanly project, or run verify-register.mjs (Node 20+, no dependencies).

# Muse Brief — Phase 2: v1.0 Hardening
## xbox-sports-recomp (VetTV-Studios fork)

Read `CLAUDE-CODE-BRIEF-V1.md` in the repo root first — its context, version note, rules, and out-of-scope list all still apply and override anything ambiguous here. Effort/model: muse-wonder-full-1.0, effort **xhigh**.

## Step 0 — Phase 1 gate (do this before ANY Phase 2 work)

Phase 2 assumes Phase 1 is done. Verify it, don't assume it:
- The upstream v0.7.5 source is imported into this repo (not just README + LICENSE)
- `docs/IMPORT-NOTES.md` exists and matches what's actually in the tree
- A clean-clone Windows build producing the installer was proven, or the exact blocker was reported

If the import/build work exists only locally, commit and push it now with the Phase 1 commit message from the v1 brief. If Phase 1 was never completed, complete it and **stop and report** — do not roll straight into Phase 2. Note: as of 2026-12-13 evening, the GitHub remote showed only the upstream commits plus the brief commits — no import commit had been pushed yet.

## Phase 2 work, in order

### 1. Disc verification (before any play test)
- NCAA Football 12: owner's own ISO from his US retail disc, no title update.
- Madden NFL 12: hash the owner's ISO **first**:
  `Get-FileHash <iso> -Algorithm SHA1`
  Must match SHA-1 `7070874ada64de42551aac6c2cc50351fe34d788` (7,838,695,424 bytes).
  - Match → proceed. Mismatch → **stop, report the actual hash, do not attempt to make the launcher accept it** (separate recomp target, owner's decision, out of scope).
- Never commit, upload, or log game files or ISO contents. Hashes and filenames in reports are fine.

### 2. Reproducible build
- A fresh clone of this fork builds the Windows installer with documented steps only — no release source-zip step for our own builds. Fix what's needed, document the final steps in the README/build docs.
- Linux/Steam Deck setup script: verify it's present and syntactically unbroken; do not rewrite it in this phase.

### 3. End-to-end verification, both titles
For **each** of NCAA Football 12 and Madden NFL 12, using the owner's ISOs:
- Launcher finds the ISO in `ISOs GO HERE` (and via Choose ISO), recognises it by content regardless of filename
- One-time game build completes; note the actual build time and disk used
- Play a **full game** start to finish
- Save, fully exit, relaunch, and confirm the save loads (save persistence)
- Log every failure with the exact error, the title, and the step it died at. A failure on one title does not cancel verification of the other.

### 4. Launcher hardening checks
- Requirements are surfaced clearly before a failed build wastes the user's time: 64-bit, DirectX 12 GPU, AVX CPU, original discs only, no title update, ~6.5 GB per game + ~2.5 GB build headroom.
- Bug-report button still works and collects only the anonymised system info from v0.7.5 (system, model, CPU, RAM, GPU/driver, screen — no names, no serial numbers).
- **Self-update audit:** fork builds must not silently pull upstream binaries. Either point update at this fork's releases or disable it with a clear in-app note. State which you did and why in the report. Changing the update endpoint was an ask-first item in the v1 brief — the owner has approved Phase 2, which includes this audit, but the report must call out the change explicitly.

### 5. README USA clarification (wording only)
- Wherever the Madden requirement is stated, write it as **"Madden NFL 12 (World — the US retail / USA, Europe pressing)"** and print the supported SHA-1 from step 1, so US owners can verify their disc.
- This changes documentation wording only — not what the launcher accepts.

### 6. Version and release prep (do NOT publish)
- Bump version to **1.0.0**.
- Draft release notes in `docs/RELEASE-NOTES-1.0.0-DRAFT.md`: what was verified, on what hardware, known issues, the disc requirements with both titles' version notes.
- **Do not publish a release, do not push a tag.** The owner publishes.

## Report back, in this shape
1. Phase 1 gate: passed as-is / completed-then-pushed / blocked (with the blocker)
2. Disc hashes: Madden match yes/no (hash shown); NCAA recognised yes/no
3. Per title: build time, full game completed yes/no, save persistence yes/no, failures with exact errors
4. Self-update: what you found, what you changed
5. Build reproducibility: clean-clone result
6. Anything you deliberately did NOT do from this brief, and why

## Out of scope (unchanged from v1 brief)
No new titles, no title-update support, no other disc regions or non-matching pressings, no game-file distribution or ISO downloading, no disc/ownership-check bypass, no rebrand removing upstream attribution or implying EA/NFL/NCAA/Microsoft endorsement, no online/multiplayer features.

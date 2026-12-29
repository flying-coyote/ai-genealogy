---
type: Methodology
title: "Chapter 3: Research Workflow"
---

# Chapter 3: Research Workflow

Research workflows degrade over time. A session starts with the best intentions, digs into one thread, and ends without closing the loop — no journal entry, no confidence update, no queue hygiene. The next session starts cold, re-covers the same ground, and adds a duplicate source. This chapter is about preventing that failure mode.

---

## Platform Research Sequence

For American genealogy 1700-1950, work platforms in this order:

1. **Ancestry** — Largest indexed record collection for US vital records, census, military, newspapers. Most researchers' primary source. Start here when a subscription is active (or through a library or FamilySearch Center); otherwise start with FamilySearch and record Ancestry as "not available" with the date.
2. **FamilySearch** — Strongest for international records and pre-1900 US. Free. Strong for LDS-adjacent communities. Record images often available where Ancestry only has indices, including many browse-only books.
3. **WikiTree** — Collaborative tree with inline citations. Useful for finding published genealogies attached to profiles and for cross-checking work against other researchers.
4. **Find A Grave** — Burial records, headstone photos, obituaries. Essential for death dates and confirming maiden names from headstones.
5. **Geni** — World Family Tree. Useful for European lineages and as a cross-check on deep ancestry. Collaborative model means quality varies.
6. **Chronicling America (loc.gov)** — Digitized US newspapers 1789-1963. Free. Strong for rural communities underrepresented on Ancestry. Use the fulltext API, not just the web UI.

**Adjust for non-US lineages.** For German ancestry: Matricula, Archion, Archivportal-D, FamilySearch German parish collections. For British Isles: FindMyPast, ScotlandsPeople, GRONI (Northern Ireland). For Scandinavian: DIS-Sverige, Arkiv Digital. Platform sequence should follow record availability, not habit.

---

## Multi-Platform Coverage

The sequence above is an order, not a menu. A direct-line ancestor in active research is not "searched" until the primary three platforms have each been either searched-with-a-hit or searched-with-a-documented-negative: **Ancestry** (indexed vitals, census, military, probate), **FamilySearch** (the records the FS index carries that Ancestry doesn't), and **WikiTree** (community cross-check, especially pre-1700). Mapping a person to FamilySearch and stopping there is the most common coverage failure — it looks like progress, since an ID is attached, while two of the three primary indexes were never queried.

So before a direct-line person is marked PROBABLE or VERIFIED, each of Ancestry and FamilySearch should show either an attached source or a `negative_searches[]` entry. A person sourced only on one platform, with no negative searches recorded on the others, has not met GPS Element 1 no matter how many sources that one platform produced. This is what the conformance checker's COV-1 and DOC-1 enforce.

When no Ancestry subscription is active, record the platform as "not available" with the date. That is a gap to take to a library or center visit, and it is not a negative.

---

## The Context-First Rule

**Never start browser research without reading the person's context cache file first.**

The cache file at `research/cache/{GEDCOM_ID}.json` contains:

- Prior platform search history (what was searched, when, what was found)
- Attached sources with their ARK URLs
- Identified gaps (what has not been found yet)
- Research mode (active vs. brick wall vs. complete)

Starting a research session without reading the cache means you will almost certainly repeat searches that were already run, reach the same conclusions, and possibly attach duplicate sources. This wastes time and degrades data quality.

"Do not repeat" applies to the same query on the same collection. Index and full-text negatives older than about six months may be rerun, and a pass may always search the same collection with a different handle (see [Negative Searches](02-evidence-standards.md#negative-searches)). A pass that relies on an earlier journal statement to exclude a candidate re-reads the record behind it first.

If no cache file exists for a person, check the research journal at `research/journals/{GEDCOM_ID}.md` — it may contain the same information in less structured form. If neither exists, the person has not been researched systematically.

---

## Session Preflight Checklist

Before opening a browser or calling any API:

- [ ] Read `research/cache/{ID}.json` — what has already been searched?
- [ ] Read `research/journals/{ID}.md` — what decisions were made, what is still open?
- [ ] Check `research/RESEARCH_PRIORITY_PLAN.md` — is this person actually a priority right now?
- [ ] Verify journal frontmatter (confidence, status) matches current `tree.json` state. If they differ, resync before proceeding — the journal may be ahead of (or behind) the tree.
- [ ] Verify the person is not collateral — check `lineage_part` and `notes`. If `lineage_part` is null and the notes suggest step-relative or in-law, parent gaps are acceptable. Do not consume research time on acceptable gaps.
- [ ] Search any sibling projects and the methodology hub for prior work on this surname and place before opening a browser. A related tree may already have solved this family (one patriarch fell to a chancery suit in one tree before the others reached him), so this is the cross-project extension of context-first.

---

## The Audit-First Rule

Before dispatching a research agent or starting any brick-wall investigation:

**Read `validation.evidence.sources` in tree.json for the target person first.**

If a T1-3 source is already attached and contains language like "daughter of", "son of", "child of", or names a parent explicitly — that is a graph-wiring bug, not a research gap. The data is in the tree, just not connected.

Fix the parent link in tree.json (5-minute edit), run the validator, done. Dispatching a research agent for a 60-minute session to find something that is already documented in the tree is the single most common source of wasted effort in AI-assisted genealogy workflows.

This check is worth running even when you are confident it will turn up nothing. It catches real bugs regularly.

---

## Known to Unknown: Prove Each Generation Before Climbing

*Added 2026-12-28, after an audit in all three sister projects.*

Work outward from the living or recently dead root, one generation at a time. Prove a parent link, or justify its grade in the journal from records that were read, before any research climbs past it. Do not search for the parents of a person whose own link to their child is POSSIBLE, UNVERIFIED, or rests on records nobody has read; work that link first.

AI research loops drift the other way. A "line end" (the furthest ancestor on a line) is visible, countable and satisfying to close, so agents keep returning to it, and each pass moves further from the root. The links in the middle, which every line end depends on, quietly keep the grade they were given years earlier. In the 2026-12-28 audit, roughly half of the links in generations 2 to 5 had never been tested against a record that states the relationship, and several "VERIFIED" grades rested only on census households or on another person's record filed under the wrong name. A free death certificate or will settled most of them in minutes.

**How to run it:**

1. **Audit from the root outward.** List every parent link by generation, nearest first; within a generation, weakest first. Line-end work is done only above a chain of links that has been audited. It is never the starting point of a pass.
2. **Work a record checklist for each link, in the originals.** For the child and each parent: birth, marriage and death records; every census year the child lived in the parents' household; probate (will, administration, distribution, guardianship); land (deeds of gift, heirs' deeds, partitions); church registers; obituaries; military, pension and Social Security application files where they apply. Each item ends in one of three states: **read** (with its citation), **not kept for that place and year** (say what shows that), or **not free online** (name the venue: center, library, by mail, paid). Nothing else closes an item.
3. **An empty search is not a negative.** An index or full-text search with no hit proves nothing until the unindexed pages have been read page by page: the browse-only image group, the enumeration district, the will or deed book for those years. Write down what was browsed. A step is never dropped because it is slow or unindexed. A search that errored is not a search.
4. **Done means the record was read.** A step counts only when the record itself was read and its citation (film or DGS number, image number, record id) is in the person's journal the same day. Say whether the image, an abstract or transcript, or only an index row was read. A written reason, a plan or "low odds" is not research, and a stop record may say nothing is left only when every checklist item is in one of the three states above.
5. **Regrade, then review.** Each link gets the grade its records support (see `02-evidence-standards.md` §Confidence Rules). Every raise, drop and identity call goes to an independent reviewer who tries to refute it before it is applied (see `05-human-judgment-gates.md`). Cut a link only on contradicting evidence; lack of proof leaves it in place at POSSIBLE.
6. **Let the person set the far limit.** Proof thins out with distance. Agree a generation at which the audit stops, and a narrower rule for the generations beyond the near ones (for example, only links with a named free record route), rather than auditing every link at every depth.

**How to check for drift:** count, by generation, the links whose grade rests on census, printed or online-tree sources only, and the links with no free step named. If generations 2 to 5 have more of either than the line ends do, the project has been climbing past unproven links.

---

## Writing Journal Entries in Real Time

Write journal entries **during** research, not after.

AI-assisted sessions are long and context-heavy. Compaction drops mid-session work. If you research for 40 minutes, find three relevant records, and then write one summary at the end — and the session then crashes or compacts — you lose 35 minutes of work.

The discipline is:

- Log platform + query + result as you go: "Ancestry, VA Death Records, searched John Henry Doe 1890-1910, found: nothing matching."
- Write a Decision Log entry at the moment you make a decision, not reconstructed later: "Accepting 1880 census match as probable father based on age and location; noting no T1 confirmation yet."
- After every source attachment: update journal with what was attached and what it proves.

The journal is your continuity layer between sessions. Treat it as the primary record; the cache file is a derived index.

---

## Notes-Field Scan Before Queuing

Before adding a person to the research queue for parent-gap work, read:

- `p['notes']` — free text field. Look for: "not in direct lineage", "collateral", "second wife", "step-", "in-law", "wrong person".
- `p['lineage_part']` — null means collateral. Confirm before queuing.

Persons who are step-relatives, in-laws, siblings of direct ancestors, or collateral kin have parent gaps that do not need to be filled. Their position in the tree is documented for context, not for lineage extension. Queuing them wastes research cycles and can lead to attaching evidence for the wrong research question.

---

## Session Close Checklist

At the end of every session that touches a person:

- [ ] All found sources attached to `validation.evidence.sources`
- [ ] Journal updated with what was done, found, and decided
- [ ] Negative searches documented in both journal and `negative_searches[]`
- [ ] Confidence recalculated against current source list — did it change?
- [ ] `upgrade_path` updated for POSSIBLE persons if the target changed
- [ ] Open concerns added to `validation.concerns[]`
- [ ] Resolved concerns moved to `validation.corrections_applied[]`
- [ ] Research queue updated: completed persons moved to completed array
- [ ] `RESEARCH_PRIORITY_PLAN.md` updated if any priorities changed
- [ ] If you documented any new patterns in `LESSONS_LEARNED.md` this session, run `python3 /path/to/ai-genealogy/starter-kit/scripts/promote-lessons.py --check` and stage any promotion candidates
- [ ] Run `python3 scripts/conformance-report.py` and confirm no new ERROR-level violations. The pre-commit gate already enforces this against `.conformance-baseline.json`, but checking at close surfaces a regression before the commit blocks on it

Skipping close hygiene means the next session restores from a degraded state. Over dozens of sessions, this compounds into a tree where confidence values do not reflect current evidence and the research queue contains items that were resolved months ago.

---

## Research Journal Format

Per-person journals live at `research/journals/{GEDCOM_ID}.md`. They are append-only — do not edit prior entries, only add new ones.

**YAML frontmatter** (update at session start/close):

```yaml
---
id: "@I12345@"
canonical_name: "John Henry Doe"
confidence: PROBABLE
last_session: 2026-04-15
status: PARTIAL
---
```

**Journal body structure:**

```
## Session 2026-04-15

### Sources Reviewed
- [what you read]

### Searches Run
- Platform: Ancestry | Collection: VA Deaths | Searched: index | Query: John Henry Doe, b.1842 | Result: no match

### Decisions
- [reasoning documented at moment of decision]

### Open Threads
- [what still needs to be done]
```

Mark each record in an entry as image read, abstract or transcript read, or index row only, and keep doubtful readings marked as doubtful in the transcription. Relationship words in records before about 1800 (son-in-law, brother, cousin, junior and senior) are quoted as written and not converted to a modern relationship without a second record.

If frontmatter confidence differs from tree.json, the tree.json value is authoritative. Resync the journal at session start.

---

## Priority Plan Staleness

`RESEARCH_PRIORITY_PLAN.md` is only useful if it reflects current tree state. Signs of staleness:

- Brick walls listed that have since been resolved
- Platform IDs marked "pending" that are already in tree.json
- Persons listed as UNVERIFIED that have been promoted
- Research targets from two phases ago still in the "current" section

Every session that makes substantive changes to the tree should update the priority plan before closing. If the plan is more than two sessions out of date, run `python3 scripts/reconcile-queue.py` and rebuild the plan from current tree state rather than trying to patch it manually.

---

## Queue Hygiene

Both `research_queue.json` and `contribution_queue.json` have `active` and `completed` arrays. Completed items that stay in `active` cause double-processing and inflate the apparent backlog.

Move resolved items to `completed` on every session wrap-up. If you are not sure whether an item is complete, check the tree — if the condition that placed it in the queue has been satisfied (parent link found, source attached, confidence upgraded), it is complete.

---

## Run Order After Bulk Changes

After any bulk operation that changes confidence, sources, or parent links:

```
python3 scripts/gps-element1-remediate.py   # GPS E1: gaps in search coverage
python3 scripts/gps-element2-remediate.py   # GPS E2: citation format issues
python3 scripts/gps-compliance-report.py    # Summary of GPS status
python3 scripts/validate-tree.py            # Schema + referential integrity
python3 scripts/reconcile-queue.py          # Sync queues to tree state
python3 scripts/recalculate-confidence.py --dry-run  # Preview confidence changes
python3 scripts/recalculate-confidence.py   # Apply
```

Always run `--dry-run` on confidence recalculation first. Bulk recalculation can demote persons if sources were removed or if the confidence rules changed since the last run. Review the diff before committing.

---

## Brick Walls

A person is a brick wall when every reasonable platform has been searched and no T1-3 evidence for the next generation has been found.

Before declaring a brick wall:

1. Run the Audit-First Rule. If a T1-3 source is already attached and names a parent, it is a wiring bug.
2. Verify negative searches are documented on all platforms in the sequence. A brick wall without documented negatives on each platform is an incomplete search, not a brick wall.
3. Check county-level record availability — some counties have complete online coverage, others have almost none. A negative search on a county with 20% record digitization is weak evidence of absence.
4. List the person's known siblings and read their later records (obituary, death record, pension, will), and the records of the people who witnessed, bonded or bought alongside the person, for a statement of the parents. Siblings stay collateral, so their own parent gaps are not queued.

Where a line end sits above a weak link, fix the weakest link below it before searching above it, because new ancestors found above an unproven link may belong to the wrong family.

When a person is confirmed as a brick wall:

```json
"research_status": {
  "status": "BRICK_WALL",
  "brick_wall_reason": "No death record found in VA pre-1912 period; 1900/1910 census not located; no probate in Augusta County records"
}
```

Document the `upgrade_path` as specifically as possible: what record collection, what repository, what date range would break this wall. This is what ONSITE research backlog entries are built from.

---

## Same-Name Check

Before a parent link is added or raised on a record that names the parent, search once for other people of the child's name, and of the named parent's, in that county and its neighbors within about fifteen years either side, and write the result in the journal entry. If a rival exists and nothing excludes them, the link is POSSIBLE. When an entry says what would overturn a link and a free search can test it, run the search and report what it returned. Writing the test down without running it is for the ones that cannot be run today.

---

## Brick-Wall Research Channel Ladder

"Every reasonable platform has been searched" needs an order and a definition of done, or three researchers each stop at a different point and call it the same thing. Work a parent-gap wall through these channels and record a negative for each one that comes up empty:

1. **FS Family Tree** — the collaborative profile and its sibling/parent consensus (a lead, never proof).
2. **FS indexed records** — census, vitals, military for the person and the candidate parent.
3. **FS Full-Text** — wills, deeds, chancery suits, OCR'd books. This is where pre-1850 Southern parentage actually breaks — a will or partition suit naming children — at a cold-query hit rate around 1 in 20, but the hits are decisive. Census, newspapers, and Find A Grave do not name the parents of an 1800-1820 rural birth.
4. **Browsable catalogue images** — court order, deed, will and tax books for the county that can be paged through but are not searched by the index or by Full-Text. Check the catalogue for them before writing that nothing is online. Tax lists and chancery suits are record types to look for here and under Full-Text.
5. **Ancestry indexed records** — the county probate, deed, and marriage collections FS Full-Text lacks. This channel is distinct from FS Full-Text and is easy to skip, so run it whenever a subscription is active, and before it lapses, because it is the perishable one. With no subscription active, record it as "not available" with the date; it then counts toward a library or center visit and not toward a negative.
6. **ThruLines** — if a DNA test is linked, for a triangulated lead (a lead, not proof).
7. **Onsite** — courthouse, state archive, parish register; the `upgrade_path` names exactly which repository and record set, and where known the film or image-set number, volume, page and the question it answers.

A wall is "exhausted on free online sources" only when channels 1 through 4 each carry a documented negative. A wall declared with no Full-Text or catalogue-image pass on file is an incomplete search wearing a brick-wall label.

---

## Cross-Record Conflicts

When a conflict involves two persons in the tree (e.g., two persons with overlapping vital dates suggesting they may be the same person, or a death date that contradicts a marriage date in a sibling's record), add the concern to **both** records.

A concern on only one side leaves the other person's record in a state that looks clean but isn't. It also means whoever is researching the other person next session has no warning.

Pattern for cross-record concerns:

```json
"concerns": [
  "INVESTIGATE: Death date 1881 conflicts with sibling @I000@'s marriage record listing this person as witness in 1884"
]
```

Use the word INVESTIGATE as a searchable prefix. When running a concern triage, grep for INVESTIGATE to find all cross-record issues at once.

---

## Temporal Impossibilities

A death date before a documented marriage, birth, land transaction, or military record is either:

- The wrong date (transcription error, calendar conversion, wrong record matched)
- The wrong person (two persons with the same name conflated)

Do not upgrade confidence for a person with an unresolved temporal impossibility. Add a `concerns` entry, document both conflicting data points and their sources, and investigate before moving on.

Common sources of date errors:

- Census age misreporting (underreporting or overreporting by 5-10 years is common)
- Julian/Gregorian calendar confusion for pre-1752 English records
- Death indexes reporting the filing date, not the death date
- Wrong record matched: "[person 106] died 1881" attributed to the wrong [person 106]

When the dates reconcile, move the explanation to `corrections_applied`. Until then, the concern blocks any upgrade.

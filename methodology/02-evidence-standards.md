---
type: Methodology
title: "Chapter 2: Evidence Standards"
---

# Chapter 2: Evidence Standards

Genealogical proof is not about accumulating sources — it is about reasoning from evidence. This chapter covers the Genealogical Proof Standard, how to apply it in an AI-assisted workflow, how confidence levels map to evidence, and the specific rules that govern what gets contributed to external platforms.

---

## The Genealogical Proof Standard (GPS)

The BCG's Genealogical Proof Standard has five elements. Every genealogical conclusion you commit to your tree should satisfy all five.

| Element | What it requires |
|---|---|
| 1. Reasonably exhaustive search | All sources that could plausibly address the question have been searched, or the gaps are documented |
| 2. Complete, accurate citations | Every piece of evidence is cited well enough that another researcher can locate the same source |
| 3. Analysis and correlation | Each source is analyzed for what it directly states vs. what can only be inferred; multiple sources are correlated |
| 4. Conflict resolution | Conflicting evidence is addressed and resolved with explicit reasoning |
| 5. Soundly reasoned conclusion | The conclusion follows from the evidence; alternative interpretations are considered and excluded |

AI can assist each element — searching platforms, drafting citations, flagging conflicts, generating competing hypotheses. GPS remains a human standard. AI output is a research aid, not a proof.

---

## Source Tier Hierarchy

| Tier | Category | Examples |
|---|---|---|
| 1 | Official government records | Birth certificates, death certificates, marriage licenses, probate wills and inventories, military service records, naturalization records, land deeds and warrants |
| 2a | Original near-contemporaneous records | Church registers in original archives, contemporaneous newspapers, original passenger manifests, original draft registrations, original county deed/will books, heraldic Visitations |
| 2b | Derivative/transcribed near-primary records | Indexed census transcriptions (Ancestry/FS), FindAGrave memorials showing a photographed stone, city directories (abstracts of records), microfilm or digital copies of registers, obituaries in a verifiable newspaper archive |
| 3 | Published derivative works and curated shared trees | Book genealogies that cite T1-2 sources inline, articles in peer-reviewed genealogical journals (NGSQ, TAG, NEHGR), peerage compilations (Complete Peerage, Burke's, thepeerage.com), encyclopedias including Wikipedia, lineage-society applications (DAR, SAR, Mayflower), FindAGrave transcriptions with no stone image, and the curated shared trees — FamilySearch Family Tree, WikiTree, Geni |
| 4 | Family documents, oral history, and undocumented lineage compilations | Family bibles, diaries, letters, oral testimony, home photographs with identified subjects, funeral-home web obituaries with no newspaper attribution, and compiled databases of user submissions that cite no underlying record (Ancestral File, Pedigree Resource File, IGI, Millennium File, Family Data Collection, AGBI, Yates *U.S. and International Marriage Records*) |
| 5 | Online member trees | Ancestry Public and Private Member Trees, MyHeritage, Rootsweb/WorldConnect, Geneanet and GenealogieOnline user trees, personal genealogy websites, and FindAGrave memorials asserting relationships or dates with neither a stone nor a cited record |

The practical consequence of this hierarchy is that most of the easily accessible online material sits at Tier 3 or below. It takes active effort to trace those claims back to T1-2 records — that effort is what genealogical research actually is.

### Curated shared trees are Tier 3; member trees are Tier 5

**Amended 2026-08-08.** Until this revision both sat in one Tier 5 row. They are different artifacts. A single collaboratively maintained tree with per-change attribution, a visible edit history, and sources attached to the profile — the FamilySearch Family Tree, WikiTree, Geni — is a published derivative work with an audit trail, and a wrong claim in it can be seen, argued with, and corrected. A private member-tree upload is one person's unreviewed assertion that no one else can edit, and the same error propagates through copies without ever being visible as a single claim.

This changes how much weight a lead carries while you chase it. It does not soften the Tier 5 Rule for either of them. Tier 3 never supports VERIFIED, a parent link resting on a shared tree alone is PROBABLE at best, and the correct action on finding a claim in any tree — shared or private — is still to trace it to the record and cite the record.

### Find a Grave is graded on the artifact, not the platform

A Find a Grave page can be any of three things, and the tier follows what is actually there:

- **A photographed stone** → 2b. The image is a derivative copy of an original inscription.
- **A transcription or index entry with no image** → 3. Somebody read something and typed it; you cannot check it.
- **A memorial asserting relationships or dates with neither a stone nor a cited record** → 5. Linked spouse and child memorials are crowdsourced pointers, not confirmed relationships.

This supersedes the flat "all FAG sources are Tier 3" rule and the six other assignments that had accumulated across project documents.

### Finding aids are not sources and carry no tier

A catalogue entry, a collection index, or a database description that tells you a record exists is a pointer. Record it as a lead, follow it to the record, and cite the record. A finding aid saying "baptism record exists at Parish X" is not itself the source; the baptism register is.

### DNA does not sit on this hierarchy

The tier hierarchy grades documents by how close they are to the event. DNA evidence answers a different question — whether two people are biologically related — and forcing it into a document tier misdescribes it. Record a DNA result as its own evidence type with the match data, segment information, and the tested relationship, and let it corroborate or contradict a documentary conclusion rather than substituting for one.

---

## The Tier 5 Rule

**Trees are research leads, not evidence.** They point to records; they do not constitute evidence. This holds for the curated shared trees at Tier 3 exactly as it holds for member trees at Tier 5 — the tier differs, the handling does not.

When a FamilySearch tree or Ancestry member tree lists someone's parents, the correct action is:

1. Find the T1-2 records that tree is (hopefully) based on.
2. Attach those records as sources.
3. Cite the records, not the tree.

A claim backed only by trees has a maximum confidence of PROBABLE, and POSSIBLE where the only support is Tier 4-5. No exceptions.

A Tier 5 source may be recorded in `evidence.sources` provided it is flagged as a lead. Storing it there is not an endorsement — it documents that the claim was examined and what it rests on, which is more useful than moving it out of sight. The confidence rules gate what it can support; its location does not.

This matters most for parent-child links. It is easy to accept a FS tree's parent assignment, tag it PROBABLE, and move on. That is how conflation spreads. Trees mix up people of the same name constantly — same given name, same surname, same general era, different people. The fact that five trees agree does not make the conclusion more reliable; they may all copy from the same original error.

---

## POSSIBLE Seeding

Newly added persons may enter the tree at POSSIBLE confidence sourced from FamilySearch tree consensus, provided:

- The person carries an `upgrade_path` field describing exactly what T1-3 evidence would promote them.
- The person is marked with the FS tree source at Tier 5.
- Their parent links are not contributed to any external platform.

POSSIBLE-seeding lets you extend a lineage speculatively for research purposes without contaminating external platforms with unverified claims. The `upgrade_path` field converts "needs more research" into a specific, actionable research target.

**The critical invariant**: POSSIBLE-confidence links are never contributed to FamilySearch, WikiTree, or any other external platform. The tree is a research workspace. External contributions require T1-3 backing.

> **Note**: POSSIBLE seeding is debated across projects. The risk is that a wrong Tier 5 link, once accepted as POSSIBLE, can attract sources for the wrong person and silently rise in confidence. See [`lessons/CONTESTED.md`](../lessons/CONTESTED.md) — "POSSIBLE seeding" entry — before adopting this pattern. The guardrails that make it acceptable: populated `upgrade_path`, validate-tree checks that flag stale POSSIBLE persons, and the non-negotiable no-external-contribution rule.

---

## Negative Searches

Documenting what you searched and found nothing is GPS Element 1 evidence. Record it. A failed search is a record of coverage and never support for a link, so the entry states the collection, the query, and whether an index, full text or page images were searched.

"Searched Ancestry indexed vital records for Virginia death certificates 1912-1940 for John Henry Doe; no match found" is a useful record. It tells future researchers, and future AI sessions, that this query has been run on this collection, so it need not be repeated as it stands. It does not close the collection. An index or full-text negative older than about six months may be rerun because those collections keep growing, and the same collection can always be searched with a different handle, such as a neighbor, spouse, tract or watercourse name, or a variant spelling.

Negative *evidence* is a different thing. It is the absence of a person from a record that had to name them if the hypothesis were true, such as a notice to heirs or a land division, and it is recorded with the reason that record should have named them.

Store negative searches in `validation.evidence.negative_searches[]` as structured entries:

```json
{
  "platform": "ancestry",
  "collection": "Virginia Deaths and Burials, 1853-1912",
  "query": "John Henry Doe, Augusta County VA",
  "date_searched": "2026-04-15",
  "result": "no match"
}
```

Also record in the research journal. If you are running multi-agent research loops, both locations ensure the negative result survives context compaction.

---

## Evidence Durability

Evidence sits on a durability spectrum, and the spectrum matters most when platform access is time-boxed — an expiring subscription, a DNA test about to lapse. Rank captures by extinction risk and re-anchor the perishable ones before the window closes.

- **Perishable — subscription-gated.** Ancestry hints and record images, ThruLines/DNA matches, Geni Pro tree matches. These disappear when the subscription does; they are not yours until re-anchored.
- **Durable — persistent and free.** A FamilySearch ARK (`ark:/61903/...`) stored in a source object, a posted WikiTree `<ref>`, and the local tree.json under version control. These survive any platform lapse.

The rule: a person whose parentage or vitals rest on a perishable source must be re-anchored to a durable one before that platform's access ends. The durable anchor for an Ancestry record is usually the same record's FS ARK — FamilySearch carries the image free — and where FS lacks it, capture the citation text verbatim into the source note so the fact survives even when the image doesn't. When a deadline is in view, capture order is highest-extinction-risk first and deepest-line first, because the closest relatives are usually already well-sourced, so working by generation front-loads the safe captures and strands the perishable deep-line ones for last, exactly backwards. A final GEDCOM export is the floor, not the plan; take it, but don't let it stand in for ARK anchoring. The conformance checker's DUR-1 flags any person carrying an Ancestry source with no durable FS-ARK anchor.

---

## Required Source Fields

Every source object must carry:

| Field | What it captures |
|---|---|
| `name` | Short display name |
| `title` | Full title as it appears in the source |
| `tier` | Integer 1-5 |
| `platform` | Where you found it |
| `type` | Record type: vital, census, church, military, probate, newspaper, tree, etc. |
| `added` | Date attached (ISO 8601) |
| `proves` | What this source establishes — be specific |
| `evidence_type` | direct, indirect, or negative |
| `ark` | Persistent URL or ARK identifier |

The `proves` field is not optional. "Birth record" is not sufficient. "Birth certificate confirms birth 15 March 1842 in Augusta County VA, parents Thomas Doe and Mary Ann Holt" is the target level of specificity. This field enables automated confidence recalculation and evidence analysis.

---

## Evidence Type

| Type | Definition | Example |
|---|---|---|
| `direct` | The source directly addresses the question without inference | A birth certificate proving the date and place of birth |
| `indirect` | The source requires inference to address the question | A 1850 census showing a 8-year-old child, from which you infer birth circa 1842 |
| `negative` | A person is absent from a record that had to name them if the hypothesis were true | A division of a man's land among all his children does not name the proposed daughter, so the entry records why the division should have named her |

Most genealogical evidence is indirect. A census does not record birth dates — it records ages, which you convert to birth years. A will that names "my son John" is direct evidence of the father-son relationship but indirect evidence of John's birth year. Track this accurately.

---

## Confidence Rules

| Confidence | Minimum evidence |
|---|---|
| `VERIFIED` | ≥2 independent Tier 1-2 sources, no unresolved blocking concerns |
| `PROBABLE` | ≥1 Tier 1-3 source |
| `POSSIBLE` | No T1-3 sources; Tier 4-5 only, or tree-only |
| `UNVERIFIED` | Not yet researched |
| `DISPROVEN` | Evidence positively contradicts the claim, and the contradiction is documented |
| `ERRONEOUS` | The claim is a known data defect — a conflation, a bad import, a wrong-person merge — retained so it is not re-added |
| `UNSUPPORTED_SEVERED` | Parent links only. The link was investigated, no support was found and it was cut, though no record shows it wrong |

**Amended 2026-12-28: a source count is not proof.** Meeting the source-count threshold does not by itself make a parent link VERIFIED. The link is VERIFIED only when a record that was read states the relationship (a death certificate naming the parent, a will naming the child, a marriage record naming the parents, a guardian's bond, an heirs' deed), noting who gave the information, or when several independent records agree with every conflict resolved and written up in the journal. It is never VERIFIED from a census household alone, a printed or compiled source alone, or an online tree alone, however many of them there are. Two practical tests from the 2026-12-28 audit:

- **Read record or index row.** An image, or an official abstract that reproduces the record's own fields (such as a Social Security application abstract or a state death index), counts as read. A bare index row from a collection whose image was not opened supports PROBABLE at most until the image is read.
- **The head's wife is not yet the mother.** A census naming a child as "son" or "daughter" of the head proves the father side better than the mother side. Treat the wife as the mother at VERIFIED only when a read record shows the marriage began before the birth with no earlier wife, at least one read record outside the census ties this child to her in person (the child as informant on her death certificate, her named as "mother" in the child's household, an obituary), and no conflict is open.

Check every source row behind a grade for the right person. In the same audit, a recurring defect was a child's or grandchild's record (birth, Social Security application, death) filed as the parent's own, which made links look proven by records about someone else.

**Amended 2026-08-08: VERIFIED requires Tier 1-2, not Tier 1 or 2a.** The table previously excluded 2b, which no instrument has ever implemented: every scorer and the conformance checker's CONF-1 count tier 1-2 inclusive, and `source.schema.json` types `tier` as an integer 1-5, so 2a and 2b cannot be written to the data at all. The prose was stricter than every gate for the life of the project, which meant it gated nothing and quietly misdescribed what a VERIFIED label in the data actually asserts.

The Tier 2a/2b distinction remains methodologically real and is worth applying when you read a source, but treat it as advisory rather than as something the validator enforces. A church register image and a census transcription are both "Tier 2" in many systems, but only the original register qualifies as Tier 2a. Two Ancestry-transcribed census records are both Tier 2b — they can support VERIFIED together only if they derive from different originals.

"Independent" means the sources do not derive from the same original record. A transcription and the original document are not independent. Two censuses both copied from the same family's self-report are borderline — they corroborate each other but share the same informant. This judgement is the researcher's; no checker can make it, because the data does not record which original a derivative came from.

Independence also depends on who was speaking. When a record states parentage, the `proves` text says who gave the information and whether they could have known it first-hand. A statement from someone who could not, such as a child's spouse or a grandchild naming the parents on a death certificate, or a marriage register entry made late in life, supports PROBABLE at most and does not count as one of the two sources for VERIFIED, and two records with the same informant count once.

The same applies to derivatives and compiled works. Those that trace to the same original record or the same compiler are one source, two compiled works are independent only when each cites a different record, and where neither cites any they are treated as one.

Indirect evidence can carry a parent link on its own. A link may be graded PROBABLE without any record that names the parent when three or more original records, read as images, point the same way (for example a land division, a run of tax lists and a guardianship) and the journal entry sets out the reasoning and the rival candidates considered. VERIFIED is unchanged by this.

**Project-specific exception, documented rather than silent**: the `kindred` tree scores VERIFIED at three or more Tier 1-3 sources rather than two at Tier 1-2. That fork is deliberate — applying the standard rule would wrongly strip 34 legitimately VERIFIED profiles whose support is genuine published work — and it is recorded here so it reads as a known divergence rather than a bug each time someone rediscovers it. Any other project adopting a fork should add it to this list.

**Zero sources = POSSIBLE maximum.** No script, no prior session, and no inherited tree value overrides this. If you find a person marked PROBABLE with no sources in `validation.evidence.sources`, that is a data quality bug to fix before any research session.

Any confidence upgrade must be backed by evidence that actually supports the new level. Confidence is not a research goal — it is a conclusion. Upgrading confidence to mark something "done" without the evidence is the most common data quality error in AI-assisted genealogy.

---

## Parent Certainty Tracking

Person confidence and parent certainty are tracked separately because a person can be VERIFIED (well-documented individual) while their parentage remains uncertain.

```json
"parent_confidence": {
  "father": {
    "status": "uncertain",
    "type": "biological",
    "evidence": ["1870 census lists possible father age 45 in same household"],
    "wikitree_status": "unconfirmed",
    "last_reviewed": "2026-04-15"
  }
}
```

Before contributing a parent-child link to any external platform, `status` must be at least `confident` with supporting T1-3 evidence in the `evidence` array. `uncertain` links stay in the local tree only.

A parent link goes to a shared tree only with the owner's yes, and only when it is PROBABLE or better on a record that names the parent, the image of that record was read, and the result of the [same-name check](03-research-workflow.md#same-name-check) is written down. This is stricter than the grade alone, so a link graded PROBABLE on indirect evidence stays local until such a record is found. Before 1750, or across an ocean, the note also says why the nearest same-name candidate is excluded. The journal entry records the platform id and what the parents were before the edit.

---

## Concerns and Corrections

**`validation.concerns[]`** is for open issues that have not been resolved:

```json
"concerns": [
  "Death date 1891 predates documented land sale 1893 — investigate"
]
```

Any unresolved concern with temporal impossibility (death before a documented later event, birth after a documented earlier event, impossible age gaps between parent and child) blocks confidence upgrades until resolved.

When two persons in the tree are involved in the same conflict, add the concern to **both** records. A cross-record conflict that is documented on only one side is only half-documented.

**`validation.corrections_applied[]`** is for resolved corrections:

```json
"corrections_applied": [
  {
    "date": "2026-04-15",
    "issue": "Death year was 1891 in original source; land sale record 1893 proves error",
    "resolution": "Death year corrected to post-1893; likely 1895 per obituary",
    "sources": ["Augusta County deed book 14 p.223", "Staunton Spectator 1895-11-04"]
  }
]
```

This array is how you close GPS Element 4 (conflict resolution). The reasoning for every correction is preserved in the record, not just in git history.

---

## Conflict Resolution

When two high-tier sources disagree, the process is:

1. Document both sources and what they state in `concerns`.
2. Investigate which is more likely to be accurate — consider informant knowledge, timing of record creation, transcription error rates.
3. Resolve with explicit reasoning.
4. Move the resolution to `corrections_applied` with the sources that support the resolution.
5. Never silently delete a conflicting source. Retain it with a note about why it was not determinative.

A person with an unresolved concern from a T1-T2 conflict should not be upgraded to VERIFIED until the conflict is documented and resolved.

---

## The `upgrade_path` Field

For every POSSIBLE-confidence person, add an `upgrade_path` field at the person level:

```json
"upgrade_path": "Locate 1860 Augusta County VA census household to confirm family membership; obtain VA marriage record for Thomas Doe and Mary Ann Holt 1838-1845"
```

This converts the abstract status "needs research" into a specific, actionable target. When you run out of easy wins and return to brick walls, the `upgrade_path` is what lets you triage efficiently across hundreds of POSSIBLE persons without re-reading their entire research history.

---

## Delayed Birth Certificates

Delayed birth certificates (common in the US South, often filed decades after birth for Social Security eligibility) may list a stepmother if the biological mother died before the certificate was filed. The informant is typically the person themselves, relying on memory.

Before treating a delayed birth certificate as T1 evidence for the mother's identity:

- Check a census from near the birth year for household composition.
- If the census shows a different woman as head-of-household or mother figure, investigate which woman is biological vs. step.
- The certificate proves the informant's belief at filing time, not necessarily biological parentage.

---

## Pre-1700 Standards

Pre-1700 genealogy operates under stricter standards because record survival is poor, the same names repeat across generations, and European trees are heavily conflated from centuries of copying.

**Minimum standard**: ≥2 independent Tier 1-2 sources on both the child and the claimed parent, explicitly linking them.

**Prohibited sources for WikiTree pre-1700 profiles**: Ancestry trees, FamilySearch collaborative tree, Geneanet user trees, personal websites. These are finding aids only — use them to trace a claim back to a parish register, will, or court record, then cite the original.

**Why this matters in practice**: A single conflated ancestor in a pre-1700 European noble lineage can cascade into hundreds of incorrect downstream assignments. The famous "Gateway Ancestors" (Plantagenet-line gateway immigrants) are particularly vulnerable because thousands of trees share the same lineage and the same errors.

When a lineage hits the pre-1700 wall and the only available sources are Tier 5, mark the person POSSIBLE, note the constraint in `upgrade_path`, and stop. Do not paper over the gap with tree-to-tree citations.

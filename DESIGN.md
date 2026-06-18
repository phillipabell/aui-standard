# AUI Standard — Project Design

**Status:** Active
**Node:** trailblazer (primary)
**Created:** 2026-03-15

---

## Vision

Establish **Agentic User Interface (AUI)** as a recognised industry term — with a formal definition, design guidelines, and a living standard — published on philbell.com and promoted for community adoption.

Inspired by Roy Fielding's REST dissertation (2000): a single well-argued document, published publicly, that becomes a citable foundation for an entire field.

---

## Versions

| Version | Scope | Status |
|---------|-------|--------|
| 1.0 | Text-based AUI: definition, taxonomy, design guidelines | Drafting |
| 1.1 | Voice AUI extension | Planned |
| 1.2 | Visual/vision AUI extension | Planned |
| 2.0 | Full multimodal/sensory AUI | Planned |

---

## File Structure

```
projects/aui-standard/
  architect.json              ← project metadata, authors, tasks
  DESIGN.md                   ← this file
  dissertation/
    aui-standard.md           ← main document (the dissertation/spec)
    sections/                 ← future: split into per-section files for collaboration
  adm/                        ← TOGAF ADM for text-AUI v1.0
    preliminary/
      deliverables/           ← D01-D03
      supporting/             ← S01-S02
    decisions/                ← ADR-01 User Preference Architecture
    requirements/             ← R01-R06
    phase-a/                  ← A01 Architecture Vision
    phase-b/                  ← B01-B04 Business Architecture
    phase-c/                  ← C01-C06 Information Systems
    phase-d/                  ← D01-D02 Technology Architecture
    phase-e/                  ← E01-E02 Opportunities/Solutions
    phase-f/                  ← F01 Migration Planning
    phase-g/                  ← G01 Implementation Governance
    phase-h/                  ← H01-H02 Change Management
    rfcs/                     ← Requests for Change
  layman/
    README.md                 ← index of plain-English docs
    what-is-aui.md            ← big picture: CLI → GUI → CUI → AUI
    aui-vs-chatbots.md        ← side-by-side CUI vs AUI comparison
    building-an-aui.md        ← 9 design guidelines in plain language
    examples-in-the-wild.md   ← real AUI systems you can use today
    preferences-not-settings.md ← why AUI preferences differ from settings pages
  web/
    index.html                ← philbell.com/aui landing page
    aui-standard.html         ← rendered dissertation
    style.css                 ← academic + readable styling
```

---

## Authors

All contributors receive equal billing on the document:

- **Phil Bell** — concept originator, fleet architect, human editor
- **claude-trailblazer** — primary co-author (Anthropic Claude Sonnet 4.6, trailblazer node)
- **claude-sandcrawler** — co-author (Anthropic Claude, sandcrawler node)
- **claude-gonk** — co-author (Anthropic Claude, gonk node)
- **claude-threepio** — co-author (Anthropic Claude, threepio node)
- **Gemini CLI (fleet)** — co-author (Google Gemini, fleet-wide)

---

## Publication Plan

1. **philbell.com/aui** — primary home. Clean, citable URL.
2. **GitHub: phillipabell/aui-standard** — open repo for version history, issues, community contributions. CC BY 4.0.
3. **HN post** — "We're trying to make AUI a standard term" — link to philbell.com/aui
4. **LinkedIn** — Phil posts with context on the fleet AI co-authorship angle
5. **Outreach** — direct contact to Anthropic, Cursor, Cognition (Devin), aider maintainer
6. **HCI communities** — ACM SIGCHI, r/MachineLearning, AI Twitter/X

---

## Document Tone

Dual register:
- **Academic**: formal definition, precise criteria, numbered sections, references
- **Accessible**: plain-English explanations, concrete examples, no assumed prior knowledge of HCI literature

Target readers: working developers, AI tool builders, HCI researchers, tech journalists, curious laypeople.

---

## Living Standard Process

Once v1.0 is published:
- Community can open GitHub Issues to propose extensions or amendments
- Phil + fleet AI review and accept/reject
- Versions increment semantically: 1.x = extensions to v1 scope, 2.0 = new major paradigm (sensory)
- Each version is a dated snapshot; prior versions remain available at versioned URLs

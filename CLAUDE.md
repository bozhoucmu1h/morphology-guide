# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a standalone documentation project (independent from LabAI) for creating a **blood cell morphology interpretation reasoning guide** (血细胞形态学判读推理指引). The core thesis is that morphology interpretation should be derived from first principles, not memorized from atlases.

## File Structure

| File | Role |
|------|------|
| `设计大纲_含审查结论.md` | Master design document: architecture, design principles, five-layer structure, and four-perspective expert review conclusions with prioritized revision items |
| `形态学判读推理指引_v0.1.md` | The guide itself (work-in-progress): currently covers foundational principles + Layer 1 (global scan) + Layer 2 (RBC interpretation) |
| `血细胞形态学分析_新人工作手册.md` | Reference handbook: factual knowledge base compiled from NCBI/ICSH/PMC sources, covering all three cell lines |

## Design Architecture

### Two Foundational Principles (根基原理)

All interpretation in the guide derives from exactly two (with a third pending) root principles:
1. **Staining chemistry** (染色化学/酸碱互染): color = chemical composition visualized
2. **Cell development** (细胞发育/成熟方向): morphology = developmental stage mapped
3. **[P1 pending]** Function-morphology correspondence (功能-形态对应): structure = functional state

### Five-Layer Interpretation Structure

| Layer | Content | Status |
|-------|---------|--------|
| Layer 0: Instrument pre-read | CBC data + scatter plots + flags before microscopy | P0 pending (all reviewers flagged this gap) |
| Layer 1: Global scan (10x) | Smear quality + three-lineage impression | v0.1 done |
| Layer 2: RBC interpretation (100x) | Size -> Color -> Shape -> Inclusions -> Arrangement -> Pattern | v0.1 done |
| Layer 3: WBC interpretation (100x) | Lineage -> Type -> Maturity -> Abnormalities -> Differential count | Not started |
| Layer 4: Platelet interpretation (100x) | Count -> Size -> Granules -> Aggregation artifacts | Not started |
| Layer 5: Three-lineage integration | Cross-lineage pattern recognition -> diagnostic direction | Not started |

### Dual-Track Design

The guide uses the same decision tree with two traversal modes:
- **Analytic Track** (分析线): step-by-step reasoning with principles expanded, for learners
- **Pattern Track** (模式线): direct pattern matching ("A+B+C -> consider X"), for experienced users

### Node Structure Standard

Every interpretation node follows a uniform structure:
1. Observation directive (where to look)
2. Anchor comparison (compare against normal standard)
3. Decision branches (max 3-4)
4. Discrimination card (only at known confusion points)
5. Principle layer (expandable "why")
6. Urgency marker (only for urgent findings)

### Urgency Tiers

Three-tier system used throughout all layers:
- **Red**: Immediate notification (minutes) - blasts, schistocytes+thrombocytopenia, parasites, APL
- **Yellow**: Same-day priority (hours) - left shift+toxic changes, NRBC increase, pancytopenia
- **Green**: Routine reporting

## Key Design Principles (from cognitive science)

- Perception priority order: size > color > shape > detail (follows natural visual attention)
- Cognitive load control: max 3 branches per decision node (Miller's Law)
- Anchor comparison: all judgments are relative to a "normal standard image"
- Normal-first: establish what's normal before identifying deviations
- Principle-driven: one principle covers many features, reducing memorization

## Expert Review Status

Four-perspective review completed (教育专家/认知科学家/资深技师/新人). Key consensus gaps:
- **P0**: Missing Layer 0 (instrument pre-read); incomplete emergency checklist
- **P1**: Missing 3rd foundational principle; WBC perception priority order needs correction (size+nuclear shape first, not granules); 5+ missing discrimination cards; need "uncertainty safety net"
- **P2-P3**: Multiple items around completeness, training design, and tooling (see 设计大纲 Section 六)

## Writing Guidelines

- The handbook (`工作手册`) is a factual reference; the guide (`推理指引`) is the principle-driven reasoning scaffold
- When extending the guide, every observation must trace back to one of the foundational principles
- Discrimination cards (鉴别卡) belong at the point of confusion in the decision tree, never in appendices
- Shape abnormalities must be organized by mechanism (membrane defect / Hb abnormality / mechanical damage / release abnormality), not by alphabetical or random order
- Use the standard node structure for all new interpretation steps
- Maintain the urgency tier markers consistently

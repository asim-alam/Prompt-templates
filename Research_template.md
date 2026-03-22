# Research Paper Animation Template

> You are building a single self-contained HTML file that visually animates and teaches the core ideas of a research paper — from absolute basics to the paper's full contribution — so that any student (even without domain expertise) can understand it deeply through interactive animations.

---

## Paper to Animate

```
Title:    [FULL PAPER TITLE]
Authors:  [AUTHORS, YEAR, VENUE — e.g. "Vaswani et al., NeurIPS 2017"]
Link:     [optional arxiv / doi link]
Domain:   [e.g. Deep Learning / Computer Vision / NLP / RL / Biology /
           Genomics / Neuroscience / Robotics / Graph / Theory / Survey / Dataset]
Difficulty: [Beginner / Intermediate / Advanced]
Paper type: [Empirical-Architecture / Empirical-Method / Theory /
             Survey / Dataset / Domain-Science]

One-sentence summary:
[e.g. "Proposes the Transformer architecture using self-attention instead of
recurrence for sequence modeling, achieving state-of-the-art on translation."]

Core problem the paper solves:
[e.g. "RNNs process sequences step-by-step, causing slow training and
vanishing gradients on long sequences."]

Core solution / key contribution:
[e.g. "Replace recurrence entirely with scaled dot-product self-attention,
enabling full parallelism and direct long-range token connections."]

Paper figures to recreate:
[e.g. "Figure 1: Transformer architecture (encoder-decoder),
       Figure 2: Scaled Dot-Product Attention and Multi-Head Attention"]

Paper plots to recreate:
[e.g. "Figure 3: Training loss curves (plain vs. residual),
       Figure 4: Ablation bar chart,
       Figure 5: t-SNE embedding of learned representations"]
```

---

## ★ Paper Type Classifier

> **Read this before choosing a chapter structure.** Do NOT default to Type A for every paper.

| Type | Signals | Examples | Use Structure |
|------|---------|----------|---------------|
| **A — Empirical-Architecture** | New neural network architecture, model, or module. Has architecture diagrams, benchmark tables, ablations. | Transformer, ResNet, BERT, ViT | Mandatory (below) |
| **B — Empirical-Method** | New training procedure, loss function, augmentation, or optimization — NOT a new architecture. Has pseudocode, training curves. | Dropout, Adam, SimCLR, LoRA, DPO | Type B structure |
| **C — Theory** | Primary contribution is a proof, bound, or theorem. May have no experiments. | PAC bounds, regret analysis, convergence proofs | Type C structure |
| **D — Survey / Position** | No new method — organizes or critiques a field. May argue for a research direction. | Field surveys, "Bitter Lesson"-style papers | Type D structure |
| **E — Dataset** | Primary contribution IS the dataset — scale, curation, annotation, baselines. | ImageNet, COCO, BIG-Bench, SQuAD | Type E structure |
| **F — Domain-Science** | Applies ML to biology, chemistry, genomics, neuroscience, or medicine. | AlphaFold, DeepVariant, Med-PaLM | Type F structure |

---

## Output Requirements

- Single HTML file — no external libraries, CDNs, or assets
- Pure HTML + CSS + vanilla JavaScript only
- Opens directly in any browser with no setup
- Professional dark academic theme (deep navy background)
- Fully responsive layout
- Smooth SVG-based animations
- Feels like an interactive lecture, not a static page
- Footer: `"Educational animation of [Paper Title] · Built with pure HTML/CSS/JS"`

---

## Landing Screen

Include a polished animated landing screen with:

- Animated particle/node canvas background (topic-themed colors)
- Floating glass-morphism card (`backdrop-filter: blur`)
- Badge: `"Research Paper Visual Explainer"`
- Title: `[Paper Title]`
- Authors + Venue line (smaller, muted)
- Subtitle: `"From first principles to the full contribution"`
- Meta pills: `[N] Chapters · [Domain] · [Paper Type] · Beginner Friendly`
- `"Begin the Journey →"` button
- Hint: `"← → arrow keys to navigate · Space to pause"`
- Card animates with gentle floating (CSS keyframe)
- **★ Extension:** Add one extra meta pill for paper type: `"Architecture Paper"` / `"Method Paper"` / `"Theory Paper"` / `"Survey"` / `"Dataset Paper"` / `"Science Application"`

---

## Chapter Structures

### Type A — Empirical-Architecture (Mandatory Structure)

#### Part 1 — Foundations (Chapters 1–3)
*Audience: absolute beginners, no domain knowledge assumed*

**Chapter 1: "The Big Picture — What Is This About?"**
- Goal: Orient the viewer. What field? Why does it matter?
- Explain the domain in the most basic terms possible
- Use a real-world analogy (not jargon)
- Show why this topic matters to everyday life
- End with: "Here is the specific challenge this paper tackles"
- Animation: simple metaphor diagram — icons, arrows, relatable scene
- Level badge: **Beginner** (green)

**Chapter 2: "The Problem — What Was Broken Before?"**
- Goal: Establish clear motivation. Why wasn't the old approach enough?
- Show the previous/standard approach visually
- Demonstrate its limitation with a concrete small example
- Make the limitation feel painful and obvious — not abstract
- Use animated comparison: old approach struggling vs. ideal behavior
- Animation: side-by-side or sequential demo of old method's failure
- Level badge: **Beginner** (green)
- Key rule: Never say "previous work was bad" — show WHY it struggled

**Chapter 3: "The Key Insight — The Aha Moment"**
- Goal: Deliver the paper's core intuition in one clear visual
- The single most important idea, in plain English
- A metaphor or analogy that makes it click
- Show the contrast: "before vs. after this idea"
- Do NOT use math yet — pure intuition only
- Animation: the "aha" moment diagram — the insight made visual
- Level badge: **Beginner** (green)
- This chapter should feel like a lightbulb turning on

#### Part 2 — The Method (Chapters 4–8)
*Audience: students with basic ML knowledge. Build complexity chapter by chapter.*

**Chapter 4: "Building Block 1 — [First Core Component]"**
- Content: The first new technical piece the paper introduces
- Rule: Introduce it visually BEFORE showing any formula
- ★ **Figure Fidelity Rule:** Reproduce official diagrams faithfully in SVG — same layout, same box labels, same data flow direction, same stacking. Only change colors to match the design system.
- Animation: step-by-step construction of this component
- Level badge: **Intermediate** (amber)

**Chapter 5: "Building Block 2 — [Second Core Component]"**
- Connect it explicitly to Chapter 4 ("now we add this to that")
- ★ Figure Fidelity Rule: same as Chapter 4
- Animation: how this connects to the previous piece
- Level badge: **Intermediate** (amber)

**Chapter 6: "Building Block 3 — [Third Core Component]"**

> ★ **Scaffolding decision tree (prevents padding):**
> - Does the paper have a third named module? → YES: cover it.
> - Does the paper combine two techniques in a novel way? → Make this "The Combination — How They Interact."
> - Does the paper have critical training tricks (warmup, label smoothing)? → Make this "Training Tricks — What Made It Actually Work."
> - Is the paper truly two-component? → **SKIP this chapter.** Merge into Chapter 7. Do not invent a third component.

- ★ Figure Fidelity Rule: same — match official paper figures
- Level badge: **Intermediate** (amber)

**Chapter 7: "The Full Architecture — Putting It Together"**
- Show the complete model/method as one unified diagram
- All components from chapters 4–6 assembled together
- Data flow through the entire system, animated end-to-end
- Label every component with its role in plain English
- Show one complete forward pass / inference example
- ★ **Figure Fidelity Rule:** Faithfully reproduce the paper's main architecture figure. Exact stack of sublayers, encoder/decoder split, residual arrows, output head — same spatial arrangement as the paper.
- Animation: full architecture diagram with animated data flow
- Level badge: **Intermediate → Advanced**

**Chapter 8: "The Math — Why It Works"**
- Introduce key equations only AFTER intuition is solid
- Present core formulas one at a time
- Every symbol explained in plain English with hover tooltips
- Connect each formula back to the visual intuition already shown
- Do NOT introduce new concepts here — only formalize existing ones
- Animation: formula building up piece by piece, connecting to diagrams
- Level badge: **Advanced** (purple)
- Key rule: If a student skips this chapter, they lose math — not intuition

#### Part 3 — Results & Impact (Chapters 9–11)

**Chapter 9: "Training Setup — How Was It Trained?"**
- Dataset used (visualize its scale and nature)
- Training objective / loss function in plain terms
- Key training decisions the authors made and why
- Hardware / compute scale (put in relatable terms)
- Animation: training loop diagram, dataset visualization
- Level badge: **Intermediate** (amber)

**Chapter 10: "Results — What Did It Achieve?"**
- Main benchmark results (visualized as charts, not tables)
- Comparison to previous approaches (bar chart or side-by-side)
- The most impressive / surprising result highlighted
- Ablation study: what happens when you remove each component
- Animation: animated bar charts, metric comparisons, before/after
- Level badge: **Intermediate** (amber)
- Key rule: Translate numbers into meaning ("3.4 BLEU better = roughly this much more accurate on translation tasks")

**Chapter 11: "Limitations & What Comes Next"**
- What this paper does NOT solve (honestly)
- Failure cases or edge cases where the method struggles
- What the paper opened up — research directions it enabled
- Papers that built directly on this work
- Animation: limitation examples, future directions branching diagram
- Level badge: **Advanced** (purple)

#### Part 4 — Synthesis (Chapter 12)

**Chapter 12: "The Complete Picture — Everything in One View"**
- Full timeline: problem → insight → method → results → impact
- Comparison table (all concepts, purpose, strength, limitation)
- One-paragraph "letter to a friend" summary of the paper
- "Why this paper matters" in 3 bullet points
- Where to go next: related papers, follow-up reading
- Animation: timeline + animated summary + comparison table
- Level badge: **Advanced** (purple)

> **Adjust chapter count based on paper complexity:**
> - Short/focused paper (3–5 contributions): 10–12 chapters
> - Medium paper (5–8 contributions): 12–16 chapters
> - Complex/multi-contribution paper: 16–20 chapters
> - Always keep Part 1 = exactly 3 chapters. Always end with a full recap chapter.

---

### Type B — Empirical-Method Structure

*Parts 1, 3, and 4 are identical to Type A. Only Part 2 changes.*

**Chapter 4: "What the Method Does — The Core Operation"**
- Show exactly what the new procedure does to data/gradients, step by step, for a tiny concrete example (3–5 items)
- Show the ALGORITHM, not an architecture. Use pseudocode visualized as a flowchart with animated execution trace
- ★ Figure Fidelity: Reproduce any algorithm box from the paper as an animated step-by-step pseudocode execution diagram

**Chapter 5: "Why It Works — The Gradient / Loss Perspective"**
- Show what the method does to the loss landscape or gradient signal
- Animation: loss curve comparison (with vs. without the method)
- Rule: Always show a BEFORE/AFTER loss curve — most intuitive signal for a method paper

**Chapter 6: "The Hyperparameters — What the Author Had to Choose"**
- Show the method's sensitive knobs and what happens when tuned well vs. poorly
- Animation: parameter sweep — animate changing one hyperparameter
- Rule: Show at least 3 values (low → recommended → high) for the most critical parameter

**Chapter 7: "Integration — Plugging It Into an Existing Model"**
- Show how the method is applied to a real architecture (e.g., how Dropout plugs into a standard MLP)
- Animation: take a familiar architecture block, show the method inserted as a highlighted modification

**Chapter 8: "The Math — Formalizing the Procedure"**
- Same as Type A Chapter 8
- Extra rule: The primary formula should be the update rule, loss term, or sampling procedure — not an architecture formula

---

### Type C — Theory Structure

#### Part 1 — Foundations (Modified)

**Chapter 1: "The Question — What Are We Trying to Prove?"**
- Make the theorem's CLAIM feel surprising and important before any proof machinery
- State what the paper claims, in plain English
- Show a concrete small case where the claim is obviously true
- Then show why generalizing it is non-trivial
- Animation: a "puzzle" diagram — why does this hold? is it always true?

**Chapter 2: "The Setup — Definitions and Assumptions"**
- Introduce only the minimum formal setup the proof requires
- Define key objects using visual representations, NOT symbolic definitions first
- State the assumptions with honest plain-English intuition for each one
- Show a counterexample where the proof WOULD fail without each assumption — making them feel necessary, not arbitrary
- Level badge: **Intermediate** (amber)

**Chapter 3: "The Core Trick — The Proof's Key Idea"**
- The single most clever step in the proof, shown intuitively
- Most proofs hinge on one non-obvious technique (coupling, potential function, the right decomposition). Identify it and make it visual
- Use a small finite example to show the trick working
- State: "If you understand this one step, you understand the proof."

#### Part 2 — The Proof (Chapters 4–8)

**Chapters 4–6: Proof Steps (one lemma per chapter)**
- Each chapter covers ONE lemma or proof step — not the whole proof
- State the lemma in plain English FIRST, then show a picture, then the formal statement, then the key argument
- Chapter 5: Connect back to Chapter 4 explicitly ("we proved X; now we need Y")
- Chapter 6: Combine the lemmas into the main theorem. Highlight where the key assumption was actually used
- Level badges: Intermediate → Advanced

**Chapter 7: "The Theorem — The Final Statement"**
- Present the complete, formal theorem statement now that intuition is fully built
- Every symbol now has a visual callback ("remember, n was the…")
- Explain what the bound means numerically with a concrete example
- Show how the bound scales (animated plot of bound as function of n)
- Level badge: **Advanced** (purple)

**Chapter 8: "Tightness — Is This the Best Possible Bound?"**
- Show the lower bound (if proved) or the known gap
- Explain what a tight bound means in practice
- Show a construction that achieves the bound (if one exists)
- Animation: upper bound bar vs. lower bound bar, animated gap

#### Part 3 — Impact (Chapters 9–11)

Same structure as Type A Part 3, adapted to theoretical results. Comparison table columns: `Theorem | Assumption | Bound | Tightness | Impact`

---

### Type D — Survey / Position Structure

#### Part 1 — Foundations (Modified)

**Chapter 1: "The Field — A Map of the Territory"**
- Show the entire field the survey covers, as a visual taxonomy
- Animation: animated taxonomy tree — clusters of related work appearing as labeled nodes

**Chapter 2: "Why Now? — What Changed to Make This Survey Needed"**
- Explain the timing and the inflection point
- Animation: timeline of the field — annotated with key events (breakthrough paper, new dataset, hardware shift)

**Chapter 3: "The Central Argument — What Does This Survey Claim?"**
- Most surveys make a central argument beyond just listing papers ("X approach is better than Y")
- Make this argument explicit with a claim diagram

#### Part 2 — The Taxonomy (Chapters 4–8)

- **Chapters 4–6:** One chapter per category of approaches. Show how each category differs from the previous.
- **Chapter 7:** "Connections — How the Categories Relate" — a connection graph with categories as nodes and relationships as labeled edges (animates edge by edge)
- **Chapter 8:** "The Recommended Taxonomy — The Survey's Own Framework" — before vs. after: "messy prior landscape" transforms into the survey's clean taxonomy

#### Parts 3 & 4 — Identical to Type A
Comparison table compares categories across key dimensions.

---

### Type E — Dataset Structure

#### Part 1 — Foundations (Modified)

**Chapter 1:** "The Task — What Problem Is This Dataset For?" — Explain the task the dataset enables (not the dataset itself)

**Chapter 2:** "Why Existing Datasets Were Insufficient" — Specific limitations of prior datasets (too small, annotation artifacts, ceiling effects)

**Chapter 3:** "The Collection Insight — What Made This Dataset Possible" — The key insight that enabled collecting data at scale

#### Part 2 — The Dataset (Chapters 4–8)

**Chapter 4: "Scale — How Big Is It?"**
- Visualize scale in relatable terms: "If it's images: how many hours to view every image at 1 sec each?"
- Rule: Never just say "N million examples." Translate to human scale.

**Chapter 5:** "Collection Pipeline — How Was It Built?" — Animated flowchart: source → filter → annotate → validate → split

**Chapter 6:** "Annotation — How Were Labels Obtained?" — Always show the inter-annotator agreement metric and explain what it means (Cohen's κ, Fleiss' κ, etc.)

**Chapter 7:** "Dataset Statistics — What Does It Look Like?" — Always show the LONG TAIL — most datasets have imbalanced categories, and hiding this is misleading

**Chapter 8:** "Splits and Evaluation Protocol" — Train/val/test split rationale, leakage prevention, official metric, human baseline

#### Parts 3 & 4 — Adapted to Datasets
Comparison table: `Old Datasets | Scale | Diversity | Label Quality | Task`

---

### Type F — Domain-Science Structure

> **Key Rule:** Domain-science papers require TWO layers of explanation — the biology/chemistry/physics AND the ML method. Neither can be skipped.

#### Part 1 — Foundations (Chapters 1–4, extended)

**Chapter 1: "The Biology (or Science) — From Scratch"**
- Explain the domain to someone with zero biology background
- Use ZERO ML jargon in this chapter. Domain only.
- Animation: biological diagram drawn simply, without scientific jargon

**Chapter 2:** "The Scientific Problem — What Biologists Couldn't Solve" — The experimental bottleneck this paper addresses

**Chapter 3:** "The ML Approach — The Bridge Idea" — Why ML is the right tool. The analogical bridge: "this is like [familiar ML task] but for [domain]"

**Chapter 4:** "Prior Computational Approaches — What Was Tried Before ML" — 2–3 prior computational methods and their specific limitations

#### Part 2 — The Method (Chapters 5–9)

**Chapter 5: "Representing the Biology as Data"** *(unique to domain-science papers — never skip)*
- Show how biological data is encoded into a format a neural network can process
- Why this representation was chosen; what information is preserved vs. lost

**Chapters 6–8:** Building blocks of the ML method (same pattern as Type A Chapters 4–6)
- Extra rule: For every technical component, add a sentence tying it back to the biology

**Chapter 9:** "Training — The Supervision Signal" — Training data, loss/supervision signal, domain knowledge embedded in the loss

#### Part 3 — Results (Chapters 10–12)

**Chapter 10:** "Scientific Validation — Wet Lab Confirmation" — Were predictions experimentally verified? The **hero experiment** (model prediction confirmed in the lab) — find it and animate it.

**Chapter 11:** "Scientific Impact — What Does This Enable?" — Drug candidates, workflow changes for practitioners

**Chapter 12:** "Limitations — Biology the Model Doesn't Understand Yet"

#### Part 4 — Synthesis (Chapter 13)
Comparison table: `Old Method | Accuracy | Speed | What It Can't Do`

---

## ★★★ Mandatory HTML Shell

> **Do NOT invent a different layout. Do NOT use a different set of IDs. Zero deviations permitted.**

### Layout Reference

```
┌──────────────────────────────────────────────────────────────┐
│ #topbar                                                      │
│  [paper title — left]  [━━━━━━━ progress ━━━━━]  [Ch N/N]  │
├───────────┬──────────────────────────────┬───────────────────┤
│ #nav      │ #stage-wrap                  │ #panel            │
│ 198px     │  ┌────────────────────────┐  │ 308px             │
│           │  │  #stage-area           │  │                   │
│ Part      │  │   ┌──────────────────┐ │  │ .etag badge       │
│ labels +  │  │   │  #stage-card     │ │  │ .paper-ref        │
│ chapter   │  │   │  SVG 800×460     │ │  │ .eh heading       │
│ list      │  │   └──────────────────┘ │  │ .eb body text     │
│           │  └────────────────────────┘  │ .cb callout       │
│ .nav-item │  #ch-overlay (part+title)    │ .wb watch box     │
│ .active   │  (72px static row above SVG) │ .qb formula box   │
│ .done ✓   │                              │ .ib plain english │
├───────────┴──────────────────────────────┴───────────────────┤
│ #bar                                                         │
│  [↺][◀][⏸][▶]  Chapter Progress ══  [0.5×][1×][2×][3×][4×]  [→Method][→Results] │
├──────────────────────────────────────────────────────────────┤
│ #footer                                                      │
└──────────────────────────────────────────────────────────────┘
```

### Complete HTML Skeleton

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>[PAPER TITLE]</title>
<style>
/* ── Reset & root ─────────────────────────────── */
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
:root{
  --bg:#050c18; --s0:#0a1525; --s1:#0e1d35; --s2:#122440;
  --bd1:#1c3454; --bd2:#254868;
  --acc:#00d4ff; --tx:#dce9ff; --tx2:#7da4cc; --tx3:#3e6080;
  --serif:'Georgia','Times New Roman',serif;
  --sans:system-ui,-apple-system,sans-serif;
  --mono:'Courier New',monospace;
}
html,body{height:100%;overflow:hidden;background:var(--bg);
  color:var(--tx);font-family:var(--sans);}

body{ display:flex; flex-direction:column; }

/* Row 1 — top bar */
#topbar{
  display:flex; align-items:center; gap:12px;
  padding:0 16px; height:44px; flex-shrink:0;
  background:var(--s0); border-bottom:1px solid var(--bd1); z-index:10;
}
#tb-title{
  font-family:var(--serif); font-size:.85rem;
  color:var(--acc); white-space:nowrap;
  overflow:hidden; text-overflow:ellipsis; flex-shrink:0; max-width:340px;
}
#tb-prog-wrap{flex:1; display:flex; align-items:center; gap:8px;}
#tb-prog-track{ flex:1; height:4px; background:var(--s2); border-radius:2px; overflow:hidden; }
#tb-prog-fill{ height:100%; width:0%; background:var(--acc); border-radius:2px; transition:width .3s linear; }
#tb-ch{ font-size:.75rem; color:var(--tx3); white-space:nowrap; flex-shrink:0; }

/* Row 2 — main content */
#main{ flex:1; display:flex; min-height:0; overflow:hidden; }

/* Left nav */
#nav{
  width:198px; flex-shrink:0;
  background:var(--s0); border-right:1px solid var(--bd1);
  overflow-y:auto; overflow-x:hidden; padding:10px 0;
  scrollbar-width:thin; scrollbar-color:var(--bd2) var(--s0);
}
#nav::-webkit-scrollbar{width:4px;}
#nav::-webkit-scrollbar-track{background:var(--s0);}
#nav::-webkit-scrollbar-thumb{ background:var(--bd2); border-radius:2px; }
#nav::-webkit-scrollbar-thumb:hover{background:var(--bd1);}
.part-label{
  font-size:.62rem; font-weight:700; letter-spacing:.12em;
  text-transform:uppercase; color:var(--tx3); padding:14px 16px 5px;
}
.nav-item{
  display:flex; align-items:center; gap:10px;
  padding:9px 16px; cursor:pointer;
  font-size:.84rem; color:var(--tx2);
  border-left:3px solid transparent; transition:all .15s; line-height:1.3;
}
.nav-item:hover{background:var(--s1); color:var(--tx);}
.nav-item.active{
  background:var(--s1); color:var(--acc);
  border-left-color:var(--acc); font-weight:600;
}
.nav-item.done{color:var(--tx3);}
/* NAV CIRCLES — solid filled, no border ring */
.nav-num{
  width:24px; height:24px; border-radius:50%;
  background:var(--s2); border:none;
  display:flex; align-items:center; justify-content:center;
  font-size:.68rem; flex-shrink:0; color:var(--tx3); font-weight:700;
}
.nav-item.active .nav-num{ background:var(--acc); color:#050c18; border:none; }
.nav-item.done .nav-num{ background:#10b981; color:#fff; border:none; }
.nav-item.done .nav-num-inner{display:none;}
.nav-item.done .nav-num::after{content:'✓'; font-size:.72rem; font-weight:700;}

/* Center stage */
#stage-wrap{
  flex:1; display:flex; flex-direction:column;
  align-items:stretch; min-width:0; background:var(--bg); overflow:hidden;
}
/* STATIC overlay row — never floats over SVG */
#ch-overlay{
  flex-shrink:0; height:72px;
  display:flex; flex-direction:column;
  align-items:center; justify-content:center; gap:1px;
  text-align:center; padding:0 16px;
  border-bottom:1px solid var(--bd1); background:var(--bg); z-index:5;
}
#ch-part{ font-size:.62rem; font-weight:700; letter-spacing:.15em; text-transform:uppercase; color:var(--tx3); line-height:1; }
#ch-title{ font-family:var(--serif); font-size:1.25rem; color:var(--tx); font-weight:400; line-height:1.25; }
#ch-sub{ font-size:.76rem; color:var(--tx2); line-height:1; }

/* Diagram card */
#stage-area{
  flex:1; display:flex; align-items:stretch; min-height:0;
  padding:16px 20px; background:var(--bg); box-sizing:border-box;
}
/* Card color = var(--s0) #0a1525 — barely above page bg.
   Do NOT use var(--s1) — that reads as noticeably lighter. */
#stage-card{
  flex:1; display:flex; min-height:0; min-width:0;
  border-radius:12px;
  border:1px solid rgba(0,212,255,0.12);
  background:var(--s0);
  overflow:hidden; /* HARD CLIP — content outside 800×460 is cut */
  box-shadow:0 0 24px rgba(0,212,255,0.04);
}
#stage{ flex:1; width:100%; min-height:0; display:block; background:transparent; }

/* Right panel */
#panel{
  width:308px; flex-shrink:0;
  background:var(--s0); border-left:1px solid var(--bd1);
  overflow-y:auto; overflow-x:visible; padding:16px;
  scrollbar-width:thin; scrollbar-color:var(--bd2) var(--s0);
}
#panel::-webkit-scrollbar{width:4px;}
#panel::-webkit-scrollbar-track{background:var(--s0);}
#panel::-webkit-scrollbar-thumb{ background:var(--bd2); border-radius:2px; }
#panel::-webkit-scrollbar-thumb:hover{background:var(--bd1);}

/* Panel components */
.etag{ display:inline-block; font-size:.6rem; font-weight:700; letter-spacing:.08em; text-transform:uppercase; padding:.18rem .55rem; border-radius:4px; margin-bottom:6px; }
.etag.tb{background:rgba(16,185,129,.12);color:#10b981;border:1px solid rgba(16,185,129,.25);}
.etag.ti{background:rgba(245,158,11,.12);color:#f59e0b;border:1px solid rgba(245,158,11,.25);}
.etag.ta{background:rgba(139,92,246,.12);color:#8b5cf6;border:1px solid rgba(139,92,246,.25);}
.etag.tt{background:rgba(6,182,212,.12);color:#06b6d4;border:1px solid rgba(6,182,212,.25);}
.paper-ref{ font-size:.65rem; color:var(--tx3); background:var(--s1); border:1px solid var(--bd1); padding:.18rem .55rem; border-radius:4px; display:inline-block; margin-bottom:.8rem; }
.eh{ font-family:var(--serif); font-size:1.1rem; font-weight:400; color:var(--tx); margin:.5rem 0 .2rem; line-height:1.3; }
.ehs{ font-size:.75rem; color:var(--tx2); margin-bottom:.6rem; line-height:1.4; }
.eb{ font-size:.82rem; color:var(--tx2); line-height:1.65; }
.eb p{ margin-bottom:.5rem; }
.kt{ color:var(--acc); border-bottom:1px dashed rgba(0,212,255,.4); cursor:help; position:relative; }
.kt:hover::after{ content:attr(data-d); position:fixed; background:#0a1e3d; border:1px solid var(--bd2); color:var(--tx); font-size:.72rem; line-height:1.5; padding:.4rem .6rem; border-radius:6px; max-width:220px; z-index:9999; pointer-events:none; white-space:pre-wrap; box-shadow:0 4px 20px rgba(0,0,0,.6); }
.cb{ background:rgba(0,212,255,.05); border:1px solid rgba(0,212,255,.2); border-left:3px solid var(--acc); border-radius:6px; padding:.7rem .9rem; margin:.7rem 0; font-size:.81rem; color:var(--tx); line-height:1.6; }
.cbl{ font-size:.6rem; font-weight:700; letter-spacing:.1em; text-transform:uppercase; color:var(--acc); margin-bottom:.25rem; }
.wb{ background:rgba(139,92,246,.05); border:1px solid rgba(139,92,246,.2); border-left:3px solid #8b5cf6; border-radius:6px; padding:.7rem .9rem; margin:.7rem 0; font-size:.81rem; color:var(--tx); line-height:1.6; }
.wbl{ font-size:.6rem; font-weight:700; letter-spacing:.1em; text-transform:uppercase; color:#8b5cf6; margin-bottom:.25rem; }
.qb{ background:rgba(245,158,11,.05); border:1px solid rgba(245,158,11,.2); border-left:3px solid #f59e0b; border-radius:6px; padding:.7rem .9rem; margin:.7rem 0; font-family:var(--mono); font-size:.8rem; color:#f59e0b; line-height:1.7; }
.qbl{ font-family:var(--sans); font-size:.6rem; font-weight:700; letter-spacing:.1em; text-transform:uppercase; color:#f59e0b; margin-bottom:.3rem; }
.ib{ background:rgba(6,182,212,.05); border:1px solid rgba(6,182,212,.2); border-left:3px solid #06b6d4; border-radius:6px; padding:.7rem .9rem; margin:.7rem 0; font-size:.81rem; color:var(--tx); line-height:1.6; }
.ibl{ font-size:.6rem; font-weight:700; letter-spacing:.1em; text-transform:uppercase; color:#06b6d4; margin-bottom:.25rem; }
.pq{ background:rgba(245,158,11,.05); border:1px solid rgba(245,158,11,.2); border-left:3px solid #f59e0b; border-radius:6px; padding:.7rem .9rem; margin:.7rem 0; font-style:italic; font-size:.8rem; color:var(--tx2); line-height:1.65; }
.pql{ font-style:normal; font-size:.6rem; font-weight:700; letter-spacing:.1em; text-transform:uppercase; color:#f59e0b; margin-bottom:.25rem; }
/* Extended panel boxes */
.db{ background:rgba(16,185,129,.05); border:1px solid rgba(16,185,129,.2); border-left:3px solid #10b981; border-radius:6px; padding:.7rem .9rem; margin:.7rem 0; font-size:.81rem; color:var(--tx); line-height:1.6; }
.dbl{ font-size:.6rem; font-weight:700; letter-spacing:.1em; text-transform:uppercase; color:#10b981; margin-bottom:.25rem; }
.pb{ background:rgba(139,92,246,.05); border:1px solid rgba(139,92,246,.2); border-left:3px solid #8b5cf6; border-radius:6px; padding:.7rem .9rem; margin:.7rem 0; font-size:.81rem; color:var(--tx); line-height:1.6; }
.pbl{ font-size:.6rem; font-weight:700; letter-spacing:.1em; text-transform:uppercase; color:#8b5cf6; margin-bottom:.25rem; }
.ab{ background:rgba(244,63,94,.05); border:1px solid rgba(244,63,94,.2); border-left:3px solid #f43f5e; border-radius:6px; padding:.7rem .9rem; margin:.7rem 0; font-size:.81rem; color:var(--tx); line-height:1.6; }
.abl{ font-size:.6rem; font-weight:700; letter-spacing:.1em; text-transform:uppercase; color:#f43f5e; margin-bottom:.25rem; }
/* Comparison table */
.rtbl{ width:100%; border-collapse:collapse; font-size:.74rem; margin:.8rem 0; }
.rtbl th{ background:var(--s2); color:var(--tx2); font-weight:600; padding:.35rem .5rem; border:1px solid var(--bd1); text-align:left; }
.rtbl td{ padding:.32rem .5rem; border:1px solid var(--bd1); color:var(--tx2); }
.rtbl .rn{ color:var(--acc); font-weight:600; }

/* Row 3 — bottom bar */
#bar{ display:flex; align-items:center; gap:8px; padding:0 12px; height:52px; flex-shrink:0; background:var(--s0); border-top:1px solid var(--bd1); }
#bctl{ display:flex; gap:5px; }
#bctl button{ width:34px; height:34px; border-radius:8px; background:var(--s1); border:1px solid var(--bd1); color:var(--tx); font-size:.95rem; cursor:pointer; display:flex; align-items:center; justify-content:center; transition:background .15s; }
#bctl button:hover{ background:var(--s2); }
#bctl button:disabled{ opacity:.3; cursor:not-allowed; }
#prog-wrap{ flex:1; display:flex; flex-direction:column; gap:3px; min-width:0; }
#prog-label{ font-size:.58rem; color:var(--tx3); letter-spacing:.06em; text-transform:uppercase; }
#prog-track{ height:6px; background:var(--s2); border-radius:3px; overflow:hidden; }
#prog-fill{ height:100%; width:0%; background:var(--acc); border-radius:3px; transition:width .05s linear; }
#speeds{ display:flex; gap:3px; }
.spd{ padding:.2rem .46rem; border-radius:6px; font-size:.7rem; background:var(--s1); border:1px solid var(--bd1); color:var(--tx2); cursor:pointer; transition:all .15s; }
.spd:hover{ background:var(--s2); color:var(--tx); }
.spd.active{ background:var(--acc); color:#050c18; border-color:var(--acc); font-weight:700; }
#skips{ display:flex; gap:5px; margin-left:4px; }
#skips button{ padding:.2rem .65rem; border-radius:6px; font-size:.68rem; background:transparent; border:1px solid var(--bd2); color:var(--tx2); cursor:pointer; transition:all .15s; white-space:nowrap; }
#skips button:hover{ border-color:var(--acc); color:var(--acc); }

/* Row 4 — footer */
#footer{ text-align:center; font-size:.62rem; color:var(--tx3); padding:5px; background:var(--s0); border-top:1px solid var(--bd1); flex-shrink:0; }

/* Responsive */
@media(max-width:920px){
  #nav{ display:none; }
  #main{ flex-direction:column; }
  #panel{ width:100%; border-left:none; border-top:1px solid var(--bd1); }
}
</style>
</head>
<body>

<!-- Row 1: Top bar -->
<div id="topbar">
  <div id="tb-title">[PAPER TITLE]</div>
  <div id="tb-prog-wrap">
    <div id="tb-prog-track"><div id="tb-prog-fill"></div></div>
  </div>
  <div id="tb-ch">Ch 1 / <span id="tb-total">?</span></div>
</div>

<!-- Row 2: Main (nav | stage | panel) -->
<div id="main">

  <!-- Left nav — built by buildNav() -->
  <div id="nav"></div>

  <!-- Center stage -->
  <div id="stage-wrap">
    <!-- STATIC overlay row: 72px, sits ABOVE the card, never overlaps SVG -->
    <div id="ch-overlay">
      <div id="ch-part"></div>
      <div id="ch-title"></div>
      <div id="ch-sub"></div>
    </div>
    <!-- Padding wrapper → rounded card → SVG -->
    <div id="stage-area">
      <div id="stage-card">
        <svg id="stage" viewBox="0 0 800 460"
             xmlns="http://www.w3.org/2000/svg"
             style="flex:1;width:100%;min-height:0;display:block;"></svg>
      </div>
    </div>
  </div>

  <!-- Right panel — innerHTML set by loadCh() -->
  <div id="panel"></div>

</div>

<!-- Row 3: Bottom bar -->
<div id="bar">
  <div id="bctl">
    <button id="btnR" title="Restart (R)">↺</button>
    <button id="btnP" title="Previous (←)" disabled>◀</button>
    <button id="btnPP" title="Play/Pause (Space)">⏸</button>
    <button id="btnN" title="Next (→)">▶</button>
  </div>
  <div id="prog-wrap">
    <span id="prog-label">Chapter Progress</span>
    <div id="prog-track"><div id="prog-fill"></div></div>
  </div>
  <div id="speeds">
    <button class="spd" data-s="0.5">0.5×</button>
    <button class="spd active" data-s="1">1×</button>
    <button class="spd" data-s="2">2×</button>
    <button class="spd" data-s="3">3×</button>
    <button class="spd" data-s="4">4×</button>
  </div>
  <div id="skips">
    <button id="skipMethod">→ Method</button>
    <button id="skipResults">→ Results</button>
  </div>
</div>

<!-- Row 4: Footer -->
<footer id="footer">
  Educational animation of [PAPER TITLE] · Built with pure HTML/CSS/JS
</footer>

<script>
// ════════════════════════════════════════════
// FILL IN THESE CONSTANTS FOR YOUR PAPER
// ════════════════════════════════════════════
const METHOD_CH  = 3;   // 0-indexed — adjust per paper type
const RESULTS_CH = 8;   // Type A: 3 & 8 | Type F: 4 & 9

// ════════════════════════════════════════════
// CHAPTERS ARRAY — one object per chapter
// ════════════════════════════════════════════
const CHAPTERS = [
  // { title, sub, part, dur, level, exp, _s:null,
  //   init(svg){...}, render(t){...}, cleanup(){...} }
];

// ════════════════════════════════════════════
// HELPER FUNCTIONS
// ════════════════════════════════════════════
const NS = 'http://www.w3.org/2000/svg';
function E(tag,attrs={}){
  const el=document.createElementNS(NS,tag);
  for(const[k,v]of Object.entries(attrs))el.setAttribute(k,v);
  return el;
}
function lerp(a,b,t){return a+(b-a)*t;}
function cl(v,lo,hi){return Math.max(lo,Math.min(hi,v));}
function lp(t,s,e){return cl((t-s)/(e-s),0,1);}
function eio(t){return t<.5?2*t*t:1-Math.pow(-2*t+2,2)/2;}
function eo(t){return 1-Math.pow(1-t,3);}
function rgba(hex,a){
  const r=parseInt(hex.slice(1,3),16),g=parseInt(hex.slice(3,5),16),b=parseInt(hex.slice(5,7),16);
  return `rgba(${r},${g},${b},${a})`;
}
function ln(p,x1,y1,x2,y2,col='#7da4cc',sw=1.5,op=1){
  const l=E('line',{x1,y1,x2,y2,stroke:col,'stroke-width':sw,opacity:op});
  p.appendChild(l);return l;
}
function arr(p,x1,y1,x2,y2,col='#7da4cc',sw=1.5,op=1,mId='arr0'){
  const l=E('line',{x1,y1,x2,y2,stroke:col,'stroke-width':sw,opacity:op,'marker-end':`url(#${mId})`});
  p.appendChild(l);return l;
}
function apath(p,d,col='#7da4cc',sw=1.5,op=1,mId='arr0'){
  const el=E('path',{d,stroke:col,'stroke-width':sw,fill:'none',opacity:op,'marker-end':`url(#${mId})`});
  p.appendChild(el);return el;
}
function rc(p,x,y,w,h,fill='none',stroke='#254868',rx=6,sw=1.5){
  const r=E('rect',{x,y,width:w,height:h,fill,stroke,rx,'stroke-width':sw});
  p.appendChild(r);return r;
}
function ci(p,cx,cy,r,fill='none',stroke='#254868',sw=1.5,op=1){
  const c=E('circle',{cx,cy,r,fill,stroke,'stroke-width':sw,opacity:op});
  p.appendChild(c);return c;
}
function tx(p,x,y,text,fill='#dce9ff',sz=13,anchor='middle'){
  const t=E('text',{x,y,fill,'font-size':sz,'text-anchor':anchor,'dominant-baseline':'middle','font-family':'system-ui,sans-serif'});
  t.textContent=text;p.appendChild(t);return t;
}
function pdot(p,col='#00d4ff',r=5){
  const c=E('circle',{cx:0,cy:0,r,fill:col,opacity:0});
  p.appendChild(c);return c;
}
function mvdot(dot,x1,y1,x2,y2,t){
  dot.setAttribute('cx',lerp(x1,x2,t));
  dot.setAttribute('cy',lerp(y1,y2,t));
  dot.style.opacity=1;
}

// Stage builder — call at start of every init()
function S(host){
  while(host.firstChild)host.removeChild(host.firstChild);
  const defs=E('defs');
  // Hard clip path — ALL content must stay inside 800×460
  const cp=E('clipPath',{id:'vb-clip'});
  cp.appendChild(E('rect',{x:'0',y:'0',width:'800',height:'460'}));
  defs.appendChild(cp);
  // Arrow markers
  const mc=['#00d4ff','#3b82f6','#8b5cf6','#f59e0b','#10b981','#f43f5e','#06b6d4','#7da4cc'];
  mc.forEach((col,i)=>{
    const m=E('marker',{id:`arr${i}`,markerWidth:'8',markerHeight:'8',refX:'6',refY:'3',orient:'auto'});
    m.appendChild(E('path',{d:'M0,0 L0,6 L8,3 z',fill:col}));
    defs.appendChild(m);
  });
  // Glow filter
  const f=E('filter',{id:'glow',x:'-30%',y:'-30%',width:'160%',height:'160%'});
  const fe=E('feGaussianBlur',{stdDeviation:'3',result:'blur'});
  const cm=E('feMerge');
  cm.appendChild(E('feMergeNode',{in:'blur'}));cm.appendChild(E('feMergeNode',{in:'SourceGraphic'}));
  f.appendChild(fe);f.appendChild(cm);defs.appendChild(f);
  host.appendChild(defs);
  // Dot-grid background (inside clipped group)
  const grid=E('g',{'clip-path':'url(#vb-clip)',opacity:'0.22'});
  for(let x=20;x<800;x+=40)for(let y=20;y<460;y+=40)
    grid.appendChild(E('circle',{cx:x,cy:y,r:'1.2',fill:'#3b5a82'}));
  host.appendChild(grid);
  return host;
}

// ════════════════════════════════════════════
// NAV BUILDER
// ════════════════════════════════════════════
function buildNav(){
  const nav=document.getElementById('nav');
  nav.innerHTML='';
  let lastPart='';
  CHAPTERS.forEach((ch,i)=>{
    if(ch.part!==lastPart){
      lastPart=ch.part;
      const lbl=document.createElement('div');
      lbl.className='part-label';
      lbl.textContent=ch.part.toUpperCase();
      nav.appendChild(lbl);
    }
    const item=document.createElement('div');
    item.className='nav-item';
    item.dataset.ch=i;
    item.innerHTML=`<span class="nav-num"><span class="nav-num-inner">${i+1}</span></span>
                    <span class="nav-text">${ch.title}</span>`;
    item.onclick=()=>loadCh(i);
    nav.appendChild(item);
  });
  document.getElementById('tb-total').textContent=CHAPTERS.length;
}

// ════════════════════════════════════════════
// ENGINE — RAF loop
// ════════════════════════════════════════════
let curCh=0, t=0, playing=true, speed=1;
let lastTs=null, pendingAdvance=false;

function frame(ts){
  requestAnimationFrame(frame);
  if(lastTs===null){lastTs=ts;}
  const dt=Math.min((ts-lastTs)/1000,0.1);
  lastTs=ts;
  if(playing && t<1){
    const ch=CHAPTERS[curCh];
    t=Math.min(t+dt*speed/ch.dur,1);
    try{ch.render(t);}catch(e){console.warn('render',e);}
    document.getElementById('prog-fill').style.width=(t*100)+'%';
    document.getElementById('tb-prog-fill').style.width=
      ((curCh+t)/CHAPTERS.length*100).toFixed(1)+'%';
  }
  if(t>=1 && playing && !pendingAdvance){
    pendingAdvance=true;
    if(curCh<CHAPTERS.length-1){
      const nx=curCh+1;
      setTimeout(()=>loadCh(nx),800);
    }
  }
}

function loadCh(idx){
  pendingAdvance=false; // FIRST LINE — always
  const prev=CHAPTERS[curCh];
  if(prev && prev.cleanup) prev.cleanup();
  document.querySelectorAll('.nav-item').forEach(el=>{
    const ci=parseInt(el.dataset.ch);
    el.classList.remove('active','done');
    if(ci<idx) el.classList.add('done');
  });
  curCh=idx; t=0; lastTs=null;
  const ch=CHAPTERS[curCh];
  document.getElementById('ch-part').textContent=ch.part;
  document.getElementById('ch-title').textContent=ch.title;
  document.getElementById('ch-sub').textContent=ch.sub||'';
  document.getElementById('panel').innerHTML=ch.exp;
  const svg=document.getElementById('stage');
  try{ch.init(svg);}catch(e){console.warn('init',e);}
  const item=document.querySelector(`[data-ch="${curCh}"]`);
  if(item) item.classList.add('active');
  document.getElementById('tb-ch').textContent=`Ch ${curCh+1} / ${CHAPTERS.length}`;
  document.getElementById('btnP').disabled=(curCh===0);
  document.getElementById('btnN').disabled=(curCh===CHAPTERS.length-1);
  document.getElementById('prog-fill').style.width='0%';
}

function wireControls(){
  document.getElementById('btnR').onclick=()=>{
    pendingAdvance=false; t=0; lastTs=null; playing=true; updatePPIcon();
    const ch=CHAPTERS[curCh];
    if(ch.cleanup) ch.cleanup();
    try{ch.init(document.getElementById('stage'));}catch(e){}
  };
  document.getElementById('btnP').onclick=()=>{ if(curCh>0) loadCh(curCh-1); };
  document.getElementById('btnPP').onclick=togglePlay;
  document.getElementById('btnN').onclick=()=>{ if(curCh<CHAPTERS.length-1) loadCh(curCh+1); };
  document.querySelectorAll('.spd').forEach(btn=>{
    btn.onclick=()=>{
      document.querySelectorAll('.spd').forEach(b=>b.classList.remove('active'));
      btn.classList.add('active');
      speed=parseFloat(btn.dataset.s);
    };
  });
  document.getElementById('skipMethod').onclick=()=>loadCh(METHOD_CH);
  document.getElementById('skipResults').onclick=()=>loadCh(RESULTS_CH);
  document.addEventListener('keydown',e=>{
    if(e.key===' '){e.preventDefault();togglePlay();}
    else if(e.key==='ArrowLeft' && curCh>0) loadCh(curCh-1);
    else if(e.key==='ArrowRight' && curCh<CHAPTERS.length-1) loadCh(curCh+1);
    else if(e.key==='r'||e.key==='R') document.getElementById('btnR').click();
  });
}
function togglePlay(){ playing=!playing; if(playing) lastTs=null; updatePPIcon(); }
function updatePPIcon(){ document.getElementById('btnPP').textContent=playing?'⏸':'▶'; }

window.addEventListener('DOMContentLoaded',()=>{
  buildNav(); wireControls(); loadCh(0); requestAnimationFrame(frame);
});
</script>
</body>
</html>
```

### Rules for Filling the Skeleton

1. Replace every `[PAPER TITLE]` and `[AUTHORS, VENUE]` slot
2. Set `METHOD_CH` and `RESULTS_CH` for your paper type
3. Populate the `CHAPTERS` array — one object per chapter
4. Landing screen (if used): full-page overlay `div#landing` before first chapter; clicking "Begin" calls `loadCh(0)` and hides the overlay
5. Add domain-specific semantic CSS variables in `:root{}` after the existing tokens
6. Do NOT rename or remove any `id=` attribute used by the engine
7. Do NOT add a `← Previous / Pause / Next →` bottom bar — `#bar` above is the only valid bar
8. Do NOT add a top-bar dot row — the top bar contains only: title | progress bar | Ch N/N

---

## Design System — Color Tokens

The base tokens are already in `:root{}` in the shell. Add semantic concept colors below them.

### Base Surfaces

| Token | Value | Use |
|-------|-------|-----|
| `--bg` | `#050c18` | Page background |
| `--s0` | `#0a1525` | Topbar, nav, panel, stage card |
| `--s1` | `#0e1d35` | Cards, hover states |
| `--s2` | `#122440` | Inputs, progress backgrounds |
| `--bd1` | `#1c3454` | Subtle border |
| `--bd2` | `#254868` | Emphasis border |
| `--acc` | `#00d4ff` | Accent — active nav, highlights |
| `--tx` | `#dce9ff` | Primary text |
| `--tx2` | `#7da4cc` | Secondary text |
| `--tx3` | `#3e6080` | Muted / label text |

### Semantic Palettes by Domain

> Assign colors to the paper's **core concepts**, not to visual roles. Every time a concept appears (SVG, labels, panel), it must use the **same color** throughout all chapters.

**Deep Learning / Architecture**
```css
--input:    #3b82f6;  /* blue   — input data */
--hidden:   #8b5cf6;  /* purple — internal representations */
--output:   #10b981;  /* green  — outputs/predictions */
--key-idea: #f59e0b;  /* amber  — the paper's main contribution */
--loss:     #f43f5e;  /* red    — errors/gradients */
--special:  #06b6d4;  /* cyan   — residuals/skip connections */
```

**Computer Vision**
```css
--pixel:    #3b82f6;  /* blue   — raw input image */
--feature:  #8b5cf6;  /* purple — extracted features */
--bbox:     #f59e0b;  /* amber  — detections/bounding boxes */
--class:    #10b981;  /* green  — class predictions */
--loss:     #f43f5e;  /* red    — training loss */
--aug:      #fb923c;  /* orange — data augmentation */
```

**Reinforcement Learning**
```css
--state:    #3b82f6;  /* blue   — environment state */
--action:   #f59e0b;  /* amber  — agent action */
--reward:   #10b981;  /* green  — positive reward */
--penalty:  #f43f5e;  /* red    — negative reward/penalty */
--policy:   #8b5cf6;  /* purple — policy network */
--value:    #06b6d4;  /* cyan   — value function */
```

**NLP / Language**
```css
--token:    #3b82f6;  /* blue   — tokens/words */
--embed:    #8b5cf6;  /* purple — embeddings */
--attn:     #f59e0b;  /* amber  — attention weights */
--context:  #10b981;  /* green  — context vectors */
--generate: #f43f5e;  /* red    — generation/output */
--mask:     #06b6d4;  /* cyan   — masking */
```

**Theory / Mathematics**
```css
--claim:    #3b82f6;  /* blue   — the theorem being proved */
--assume:   #f59e0b;  /* amber  — assumptions/preconditions */
--bound:    #10b981;  /* green  — the proven bound/guarantee */
--gap:      #f43f5e;  /* red    — known gap/open problem */
--lemma:    #8b5cf6;  /* purple — intermediate lemmas */
--tight:    #06b6d4;  /* cyan   — tight constructions */
```

**Survey / Taxonomy**
```css
--cat1:     #3b82f6;  /* blue   — first category */
--cat2:     #8b5cf6;  /* purple — second category */
--cat3:     #10b981;  /* green  — third category */
--gap:      #f43f5e;  /* red    — identified gaps */
--new:      #f59e0b;  /* amber  — the survey's new taxonomy */
--connect:  #06b6d4;  /* cyan   — cross-category connections */
```

**Dataset**
```css
--raw:      #3b82f6;  /* blue   — raw collected data */
--process:  #8b5cf6;  /* purple — processing pipeline stages */
--label:    #f59e0b;  /* amber  — annotations/labels */
--split:    #10b981;  /* green  — train/val/test splits */
--artifact: #f43f5e;  /* red    — annotation artifacts/noise */
--human:    #06b6d4;  /* cyan   — human performance baseline */
```

**Biology / Genomics**
```css
--seq:      #3b82f6;  /* blue   — DNA/RNA/protein sequences */
--struct:   #8b5cf6;  /* purple — 3D structure/conformation */
--func:     #10b981;  /* green  — biological function/activity */
--pred:     #f59e0b;  /* amber  — model prediction */
--exp:      #06b6d4;  /* cyan   — experimental ground truth */
--error:    #f43f5e;  /* red    — prediction error/uncertainty */
```

**Robotics / Control**
```css
--state:    #3b82f6;  /* blue   — robot state */
--action:   #f59e0b;  /* amber  — motor commands */
--env:      #10b981;  /* green  — environment/world model */
--plan:     #8b5cf6;  /* purple — planned trajectory */
--obs:      #06b6d4;  /* cyan   — sensor observations */
--collision:#f43f5e;  /* red    — failure/collision */
```

**Graph / Network**
```css
--node:     #3b82f6;  /* blue   — graph nodes */
--edge:     #8b5cf6;  /* purple — edges/connections */
--msg:      #f59e0b;  /* amber  — messages passed between nodes */
--agg:      #10b981;  /* green  — aggregated representations */
--global:   #06b6d4;  /* cyan   — global graph features */
--label:    #f43f5e;  /* red    — node/graph prediction labels */
```

### Typography

| Use | Font |
|-----|------|
| Headers / titles | `Georgia, 'Times New Roman', serif` |
| Body / UI text | `system-ui, -apple-system, sans-serif` |
| Formulas / code | `'Courier New', monospace` |

---

## SVG Animation System

### Stage & Background

- **ViewBox:** `viewBox="0 0 800 460"` for every chapter
- **Background:** SVG sits inside `#stage-card` (`background: var(--s0)` = `#0a1525`, `border-radius: 12px`, faint cyan hairline border). SVG's own background is `transparent`. The dot-grid drawn by `S()` renders on top of the card. Do NOT set a background fill on the SVG root.
- **Effects:** `feGaussianBlur` glow filter available via `filter="url(#glow)"`

### ★ Coordinate Bounds Rule — Critical

> All SVG elements MUST be positioned within `x: 0–800, y: 0–460`. Elements outside are hard-clipped by `#stage-card overflow:hidden` AND by `vb-clip` clipPath defined in `S()`.

**Always wrap chapter content in a clipped group:**

```javascript
init(svg) {
  const host = S(svg);
  // ★ ALWAYS do this:
  const g = E('g', {'clip-path': 'url(#vb-clip)'});
  host.appendChild(g);
  // Add all elements to g, not directly to host
  this._s = { g, ... };
}
```

**Layout planning — before writing any init() code:**
1. Count columns → divide 800px → column width
2. Count rows → divide 460px → row height
3. Safe area: `x: 20–780, y: 20–440` (20px margin all sides)
4. Keep ALL text, boxes, arrows inside `x:20–780, y:20–440`
5. For wide diagrams: shrink boxes before pushing them off-screen

**Common overflow causes and fixes:**

| Problem | Fix |
|---------|-----|
| Box at `x=750, width=100` → right edge 850 → clipped | `x=680, width=100` (right edge=780 ✓) |
| `text-anchor="start"` at `x=760` with long string | `anchor="end"` at `x=778`, or shorten the string |
| Arrow marker-end overshoots border | End line 8px short of edge |
| Vertical stack growing past `y=460` | Reduce box heights |

### Helper Functions Reference

```javascript
// Stage builder
S(host)                              // wipes SVG, rebuilds defs+grid+glow

// Element creators
E(tag, attrs)                        // createElementNS shorthand
ln(p, x1,y1, x2,y2, col, sw, op)    // line
arr(p, x1,y1, x2,y2, col, sw, op)   // arrow with arrowhead
apath(p, d, col, sw, op)             // curved arrow path
rc(p, x,y, w,h, fill, stroke, rx)   // rounded rect
ci(p, cx,cy, r, fill, stroke, sw)   // circle
tx(p, x,y, text, fill, sz, anchor)  // SVG text
pdot(p, col, r)                      // moving signal dot (starts hidden)
mvdot(dot, x1,y1, x2,y2, t)         // interpolate dot position

// Math
lerp(a,b,t)     // linear interpolation
cl(v,lo,hi)     // clamp
lp(t,s,e)       // local progress 0→1 within window [s,e]
eio(t)          // ease-in-out quadratic
eo(t)           // ease-out cubic
rgba(hex,alpha) // hex + alpha → rgba string
```

**Extended helpers (for extended figure types):**

```javascript
lc(p, pts, col, sw)               // loss curve / line chart polyline
hm(p, x,y,w,h, val, lo,hi, c1,c2) // heatmap cell (color interpolated)
hb(p, x,y, w,h, fill, label)     // histogram bar with label
sd(p, cx,cy, r, col, label)      // scatter dot with hover tooltip
tn(p, cx,cy, label, col, sub)    // taxonomy tree node
te(p, x1,y1, x2,y2, label, col) // taxonomy edge with label
```

### Animation Timing Contract

Every `render(t)` must follow this schedule:

| Time window | Action |
|-------------|--------|
| `0.00 – 0.15` | Background / stage elements fade in |
| `0.15 – 0.25` | First concept element appears |
| `0.25 – 0.55` | **PRIMARY animation** — the main concept plays out |
| `0.55 – 0.75` | Supporting details, labels, connections appear |
| `0.75 – 0.90` | Formula or key equation fades in (if applicable) |
| `0.90 – 1.00` | Final state holds with gentle pulse/glow |

### Animation Techniques

```javascript
// Core techniques
el.style.opacity = lp(t, base+i*.06, base+i*.06+.14) // opacity stagger
mvdot(dot, x1,y1, x2,y2, (t*speed)%1)                // moving signal dot
.4 + .4*Math.sin(t*12)                                 // node glow pulse
rc_height = lp(t,s,e) * maxHeight                      // bar growth
Math.floor(lp(t,s,e)*targetValue)                      // counter animation

// Extended techniques
// Loss curve: draw up to index floor(lp(t,s,e)*N) — animate left to right
// Heatmap: cells stagger row by row; t = 0.25 + row*(0.35/numRows)
// t-SNE: dots start random (t=0.15), animate to cluster positions (t=0.55)
// Taxonomy: nodes appear staggered, then edges draw with strokeDashoffset→0
// Bound: two horizontal lines converging as t→1
// Pipeline: cursor rect jumps from box to box at fixed t intervals
```

---

## Figure Fidelity System

### Architecture Diagrams

| What MUST match | What CAN change |
|-----------------|-----------------|
| Same spatial arrangement | Colors (use design system palette) |
| Same box labels (exact text from paper) | Exact pixel sizes (fit 800×460) |
| Same data flow direction | Opacity fade-in order |
| Same stacking/depth structure | Animated signal dots overlaid |
| Same connectivity | |
| Residual/skip connections as dashed lines | |

### Extended Plot Types

**Loss Curves:**
- Same number of curves, same relative shape, same axis labels, same ordering
- Animate: path grows left-to-right (initialize `d='M 0 0'` in `init()`, compute partial path in `render(t)`)
- Label each curve at its endpoint with color-matched text

**Attention Heatmaps:**
- Same token labels, same dominant attention pattern, same grid size
- Always render a colorbar (20 thin rects, labeled "low"/"high")
- Animate: cells appear row by row; add scanner line that sweeps across

**t-SNE / UMAP:**
- Same number of clusters, same relative positions, same class labels
- Use 15–30 dots per cluster (not 3–5)
- Animate: dots start at center → spread to cluster positions → color by class

**Ablation Bar Charts:**
- Same ablation conditions, same ordering, "Full Model" as reference bar
- Draw "Full Model" bar in `--key-idea` color (amber)
- Animate bars growing from zero; add value labels and delta annotations

**Tables:** Never render as static HTML in SVG. Convert to:
- 2D metric comparison → heatmap (rows=models, cols=tasks, colored by tier)
- Single primary metric → horizontal bar chart sorted by performance
- Ablation (present/absent) → checkmark grid with performance bar

**Pseudocode:**
- Same step names/variable names as the paper; same step count
- Use a "program counter" colored rect that moves from step to step
- `step = floor(lp(t,0.15,0.85)*N)`

---

## Explanation Panel Components

### HTML Blocks

```html
<!-- Level badges -->
<span class="etag tb">Beginner</span>      <!-- green -->
<span class="etag ti">Intermediate</span>  <!-- amber -->
<span class="etag ta">Advanced</span>      <!-- purple -->
<span class="etag tt">[Paper Type]</span>  <!-- teal — show on ch 1 & recap -->

<!-- Citation badge (show on every chapter) -->
<span class="paper-ref">[Authors, Year]</span>

<!-- Section heading -->
<h2 class="eh">Heading</h2>
<p class="ehs">One-line context</p>

<!-- Body text with tooltips -->
<div class="eb">
  <p>Text with <span class="kt" data-d="term|Full definition on hover">
  key terms</span> highlighted.</p>
</div>

<!-- Key insight callout (cyan left border) -->
<div class="cb">
  <div class="cbl">💡 Key Insight</div>
  The most important takeaway — one clear sentence.
</div>

<!-- Paper quote -->
<div class="pq">
  <div class="pql">📄 From the Paper</div>
  "Exact quote from the paper, section X.X"
</div>

<!-- Formula box (amber monospace) -->
<div class="qb">
  <div class="qbl">Equation N</div>
  formula here
</div>

<!-- Plain English box -->
<div class="ib">
  <div class="ibl">🧠 In Plain English</div>
  What this formula actually computes, in one sentence.
</div>

<!-- Watch instruction (purple left border) -->
<div class="wb">
  <div class="wbl">👁 Watch the Animation</div>
  Specific instruction telling viewer what to look at.
</div>

<!-- Domain science context (teal — for Type F papers) -->
<div class="db">
  <div class="dbl">🔬 The Biology / Science</div>
  One sentence connecting back to the biological phenomenon.
</div>

<!-- Proof step (for Type C papers) -->
<div class="pb">
  <div class="pbl">📐 Proof Step</div>
  What this step establishes and why it's needed.
</div>

<!-- Assumption callout (for Type C papers) -->
<div class="ab">
  <div class="abl">⚠️ Assumption</div>
  The formal assumption plainly stated, plus what breaks if removed.
</div>

<!-- Comparison table (final recap only) -->
<table class="rtbl">
  <thead><tr><th>Concept</th><th>Purpose</th><th>Strength</th><th>Limitation</th></tr></thead>
  <tbody>
    <tr><td class="rn">Name</td><td>…</td><td>…</td><td>…</td></tr>
  </tbody>
</table>
```

---

## Interaction Requirements

> ⚠️ **CRITICAL — Read before writing any UI code**
>
> **NEVER** add an "Advance", "Next Slide", "Continue", "Step →", or any click-to-proceed button.
>
> The animation MUST play automatically via `requestAnimationFrame` from the moment the chapter loads. The viewer watches — they do not click through steps. Buttons control **playback only**.
>
> An "Advance" button means the animation engine is broken. Fix the RAF loop — do not paper over it with a manual step button.

### Bottom Bar Layout

```
[↺] [◀] [⏸] [▶]  |  Chapter Progress ══════  |  0.5× 1× 2× 3× 4×  |  → Method  → Results
```

| Button | Action | What it NEVER does |
|--------|--------|-------------------|
| ↺ Restart | resets `t=0`, re-inits SVG | does not stop RAF |
| ◀ Prev | calls `loadCh(curCh-1)` | does not mutate `t` |
| ⏸ Pause | sets `playing=false` | does not cancel RAF |
| ▶ Play | sets `playing=true` | does not call `render()` |
| ▶ Next | calls `loadCh(curCh+1)` | does not mutate `t` |
| 0.5–4× | sets speed multiplier | does not call `render()` |
| → Method | calls `loadCh(METHOD_CH)` | does not mutate `t` |
| → Results | calls `loadCh(RESULTS_CH)` | does not mutate `t` |
| **RAF loop** | **calls `render(t)` every frame** | **ONLY caller of `render()`** |

### Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Space` | Play / Pause |
| `←` | Previous chapter |
| `→` | Next chapter |
| `R` | Restart chapter |

---

## Teaching Quality Rules

### Every Chapter Must Have All Four

1. ✅ One-sentence plain-English summary at the top of the panel
2. ✅ One concrete real-world example (not abstract)
3. ✅ One animated diagram (nothing is text-only)
4. ✅ One "👁 Watch" instruction telling the viewer what to observe

### Progressive Disclosure Order

1. Real-world analogy / intuition (no jargon)
2. Visual diagram (what it looks like)
3. Concrete small example (step by step)
4. Technical name + definition (jargon now OK, was shown first)
5. Formula (only after 1–4 complete)
6. Connection to paper's claim (tie it back)

> **Theory papers:** Add step 0 — state the claim informally as a surprising fact before the analogy.
>
> **Domain-science papers:** Add step 6.5 — biological interpretation ("In protein terms, this attention weight is telling us which residues co-evolved…")

### Jargon Rules

| Level | Max new jargon terms |
|-------|---------------------|
| Beginner | 2 per chapter |
| Intermediate | 4 per chapter |
| Advanced | Unlimited |

> **Domain-science papers:** Track TWO jargon budgets — ML jargon AND domain jargon, with the same limits for each.

### Analogy Rules

- Every component needs one real-world analogy
- Analogies must be from everyday life (cooking, libraries, filing cabinets, post offices, construction, sports — NOT other ML papers)
- State explicitly: "Think of X as a Y"
- Reference the analogy again when showing the formula

### Number Translation Rule

- Never show a metric number without context
- Always translate: "BLEU 41.0 vs 38.1 = roughly this % improvement in translation quality — noticeable to a human reader"
- Show numbers as animated bar charts, not raw tables
- **Theory papers:** Show the SCALING of a bound as an animated plot (x-axis = sample size n, y-axis = bound value, with a "you are here" marker)

---

## Code Architecture

### Chapter Object Structure

```javascript
{
  title:   string,          // shown in nav + stage overlay
  sub:     string,          // one-line subtitle in overlay
  part:    string,          // "Foundations" | "Method" | "Results" | "Recap"
  dur:     number,          // animation duration in seconds (20–40)
  level:   "beg"|"int"|"adv",
  exp:     string,          // right panel HTML
  _s:      null,            // mutable state storage
  init(svg):    function,   // build SVG, store refs in this._s
  render(t):    function,   // animate at time t ∈ [0,1]
  cleanup():    function    // release refs, set this._s = null
}
```

### State Management Rules

- `this._s` stores ALL SVG element references for a chapter
- `init()` is called ONCE when chapter loads
- `render(t)` is called EVERY frame — must be pure (no side effects)
- `cleanup()` is called when leaving the chapter
- Never store mutable state outside `this._s`

### Performance Rules

- Do NOT create DOM elements inside `render()` — only mutate existing ones
- Use `element.style.opacity`, `setAttribute()` — not `innerHTML` in `render()`
- Keep `render()` under ~30 lines of actual logic per chapter

---

## Engine Bug Fixes

### Bug 1: Auto-Advance Race Condition (Critical)

**Symptom:** When chapter finishes, player races to the last chapter instead of advancing one step.

**Fix — implement exactly:**
```javascript
// Module scope:
let pendingAdvance = false;

// Inside frame():
if (t >= 1 && playing && !pendingAdvance) {
  pendingAdvance = true;
  if (curCh < CHAPTERS.length - 1) {
    const nextCh = curCh + 1;      // ← capture NOW, not at timeout
    setTimeout(() => loadCh(nextCh), 800);
  }
}

// loadCh() FIRST LINE:
function loadCh(idx) {
  pendingAdvance = false;          // ← reset gate for new chapter
  // ...
}
```

**Do NOT use:**
- `if (t >= 1) setTimeout(() => loadCh(curCh + 1), 800)` — `curCh` captured at wrong time
- `let advanced = false;` approach — never resets, breaks chapter 2+
- `cancelAnimationFrame` before setTimeout — stops all animation

### Bug 2: Tooltip Overflow Clipping

```css
#panel { overflow-y: auto; overflow-x: visible; }
.kt:hover::after { position: absolute; z-index: 9999; }
```

### Bug 3: render() Called Before init() Completes

```javascript
render(t) {
  const s = this._s;
  if (!s) return;       // ← guard every render
  // ... rest of render
}
cleanup() { this._s = null; }
```

### Bug 4: Arrow Marker Conflicts Across Chapters

Define ALL arrow markers in `S()` — never inside individual `init()` functions. `S()` is called on every chapter load, so markers defined there are always fresh.

### Bug 5: Heatmap Flicker on Chapter Re-Entry

```javascript
init(svg) {
  const host = S(svg);
  // ... create cells ...
  cells.forEach(c => c.style.opacity = '0');   // ← explicit reset
  this._s = { cells, ... };
}
```

### Bug 6: Loss Curve Path Element Reuse

```javascript
// In init(): set empty placeholder
const path = E('path', {d:'M 0 0', stroke:'#3b82f6', 'stroke-width':'2', fill:'none'});

// In render(t): compute partial path each frame
const n = Math.max(2, Math.floor(lp(t,0.15,0.75) * s.pts.length));
const seg = s.pts.slice(0, n);
const d = 'M ' + seg.map(([x,y]) => `${x},${y}`).join(' L ');
s.path.setAttribute('d', d);
```

### Bug 7: dt Spike After Pause

```javascript
function togglePlay() {
  playing = !playing;
  if (playing) lastTs = null;   // ← prevents dt spike on resume
  updatePlayIcon();
}
```

### Bug 8: Missing lastTs Reset in loadCh()

Set `lastTs = null` immediately after `t = 0` inside `loadCh()`. Without this, the first frame of the new chapter has a huge dt equal to time spent on the previous chapter.

---

## Quality Checklist

### Content
- [ ] Chapter 1 requires ZERO prior knowledge
- [ ] Paper's core contribution clear by end of Chapter 3
- [ ] Every formula has a plain-English explanation in `.ib` box
- [ ] Every key term is a `.kt` tooltip
- [ ] Results chapter includes actual numbers from the paper
- [ ] Limitations chapter is honest (not just promotional)
- [ ] Final chapter has a complete comparison table

### Figure Fidelity
- [ ] Every official architecture figure reproduced faithfully in SVG
- [ ] Box labels match exact text from the paper figure
- [ ] Data flow direction matches the paper
- [ ] Stacked/depth structures rendered as layered SVG boxes with offsets
- [ ] Residual/skip connections drawn as dashed paths
- [ ] Loss curves: same number of curves, shape, and labels
- [ ] Heatmaps: colorbar rendered, token labels present, correct grid size
- [ ] t-SNE: correct clusters, 15+ dots per cluster, legend shown
- [ ] Ablation charts: "Full Model" bar highlighted, delta annotations shown
- [ ] Tables converted to visual chart (NOT raw HTML table in SVG)

### Animation
- [ ] Every chapter has at least ONE moving element
- [ ] No chapter is just static text with opacity fades
- [ ] Signal dots travel paths that follow arrow routes
- [ ] Bar charts animated growing from zero (not opacity-fade from full height)
- [ ] Loss curve grows left-to-right
- [ ] Heatmap cells stagger row-by-row
- [ ] t-SNE dots animate FROM random → TO cluster positions
- [ ] Colors consistent — same concept = same color throughout
- [ ] No `render()` throws errors at any `t ∈ [0,1]`

### Engine Correctness
- [ ] NO "Advance", "Next Slide", "Continue", or "Step" button anywhere
- [ ] RAF loop runs continuously — `render()` is ONLY called from `frame()`
- [ ] `pendingAdvance` flag implemented — no race condition
- [ ] `loadCh()` resets `pendingAdvance` as its FIRST line
- [ ] `nextCh` captured as `const` before `setTimeout`
- [ ] All SVG markers defined in `S()`, not in individual `init()`
- [ ] Every `render()` starts with `const s = this._s; if(!s) return;`
- [ ] `init()` wrapped in `try/catch` at the `loadCh()` call site
- [ ] `lastTs = null` set in BOTH `loadCh()` AND `togglePlay()`
- [ ] `dt` capped at 0.1 seconds
- [ ] Heatmap cells reset to opacity 0 at end of `init()` (Bug 5)
- [ ] Loss curve path initialized to `'M 0 0'` in `init()` (Bug 6)

### Bottom Bar UI
- [ ] Bottom bar has exactly: ↺ ◀ ⏸ ▶ | progress bar | 0.5× 1× 2× 3× 4× | → Method → Results
- [ ] Active speed pill highlighted with `var(--acc)` background
- [ ] Default speed = 1× (`1×` pill has class `active` in HTML)
- [ ] ⏸ icon swaps to ▶ when paused and back to ⏸ when playing
- [ ] Progress bar fill tracks `t` in real time
- [ ] `btnP` disabled when `curCh === 0`
- [ ] `btnN` disabled when `curCh === CHAPTERS.length - 1`
- [ ] Space / ← / → / R keyboard shortcuts wired and functional

### Visual Polish
- [ ] Nav scrollbar: dark (4px, `var(--s0)` track, `var(--bd2)` thumb)
- [ ] Panel scrollbar: same dark styling as nav
- [ ] `#stage-card` background = `var(--s0)` (#0a1525), NOT `var(--s1)` (#0e1d35)
- [ ] `#stage-card` border = `rgba(0,212,255,0.12)` — faint cyan hairline only
- [ ] `#stage` SVG background is transparent
- [ ] Nav pending circles: solid fill `var(--s2)`, NO border ring
- [ ] Nav active circles: solid fill `var(--acc)` = cyan, no border
- [ ] Nav done circles: solid fill `#10b981` = green, ✓ inside, number hidden
- [ ] Nav number circles 24×24px
- [ ] `#ch-overlay` is `position:static` (72px flex row ABOVE SVG)
- [ ] `#stage` SVG has `flex:1` and `min-height:0`

### SVG Coordinate Bounds
- [ ] ALL SVG elements within `x:0–800, y:0–460` (safe area: 20–780, 20–440)
- [ ] Every `init()` wraps content in `E('g',{'clip-path':'url(#vb-clip)'})`
- [ ] `S()` defines `clipPath id="vb-clip"` covering 800×460
- [ ] No box's right edge exceeds `x=780`; no bottom edge exceeds `y=440`
- [ ] Wide diagrams scale box sizes DOWN before extending beyond 800px

### Paper-Type-Specific
- [ ] **Theory:** Each proof step chapter covers exactly ONE lemma
- [ ] **Theory:** Bound shown as animated scaling plot
- [ ] **Survey:** Chapter 1 shows taxonomy tree of the whole field
- [ ] **Dataset:** Scale shown in human-relatable terms
- [ ] **Dataset:** Inter-annotator agreement metric explained and visualized
- [ ] **Dataset:** Long-tail distribution shown honestly
- [ ] **Domain-Science:** Chapter 1 contains zero ML jargon
- [ ] **Domain-Science:** Every ML component has a biological interpretation
- [ ] **Domain-Science:** Hero experiment animated in results chapter

### Polish
- [ ] Paper title + authors visible in landing card
- [ ] Paper type badge visible in landing card
- [ ] Paper citation badge shown in every chapter's right panel
- [ ] Footer credit at bottom of page
- [ ] No console errors on load or chapter navigation
- [ ] All chapters have part labels (Foundations / Method / Results / Recap)

---

## Example Usage

### ResNet — Deep Residual Learning (Type A)

```
Title:      Deep Residual Learning for Image Recognition
Authors:    He, Zhang, Ren, Sun — Microsoft Research, CVPR 2016
Domain:     Computer Vision / Deep Learning
Paper type: Empirical-Architecture
METHOD_CH:  3  (0-indexed)
RESULTS_CH: 8

Chapter 1  → "How computers recognize images" (metaphor)
Chapter 2  → "The degradation problem — why deeper ≠ better?"
Chapter 3  → "The skip connection idea — a shortcut for gradients"
Chapter 4  → Faithful Figure 2: The residual block in detail
Chapter 5  → "Stacking blocks into ResNet-50/101/152"
Chapter 6  → "Training Tricks — Batch Norm Inside Residual Blocks"
             (scaffolding decision: batch norm is the genuine 3rd piece)
Chapter 7  → "Full ResNet architecture"
Chapter 8  → "The math — residual learning formalized"
Chapter 9  → "Training on ImageNet"
Chapter 10 → "ILSVRC 2015 results — 3.57% top-5 error"
             (animated bar chart for Figure 4, loss curve for Figure 3)
Chapter 11 → "Limitations and follow-up (ResNeXt, DenseNet)"
Chapter 12 → "Complete recap"
```

### VC Dimension — Learnability Theory (Type C)

```
Title:      PAC Learning / VC Dimension foundational paper
Domain:     Theory / Statistical Learning
Paper type: Theory

Chapter 1  → "The Question: Can any function be learned from examples?"
Chapter 2  → "Setup: hypotheses, samples, error — definitions visualized"
Chapter 3  → "The Core Trick: shattering and the VC dimension"
Chapter 4  → "Lemma 1: Uniform convergence over finite classes"
Chapter 5  → "Lemma 2: Sauer's lemma — growth function bound"
Chapter 6  → "Assembly: combining the lemmas into the main bound"
Chapter 7  → "The Theorem: full formal statement + animated scaling plot"
Chapter 8  → "Tightness: the lower bound construction"
Chapter 9  → "Validation: empirical sample complexity vs. the bound"
Chapter 10 → "Consequences: what algorithm designers can now assume"
Chapter 11 → "Open questions: infinite VC dimension, kernel methods"
Chapter 12 → "Complete recap: theorem, assumptions, bound, impact"
```

### ImageNet (Type E)

```
Title:      ImageNet Large Scale Visual Recognition Challenge
Authors:    Russakovsky et al., IJCV 2015
Domain:     Computer Vision / Dataset
Paper type: Dataset

Chapter 1  → "The Task: recognizing objects in photos"
Chapter 2  → "Why old datasets (Caltech-101, PASCAL) weren't enough"
Chapter 3  → "The Collection Insight: Amazon Mechanical Turk at scale"
Chapter 4  → "Scale: 1.2 million images — visualized as human hours"
Chapter 5  → "Collection Pipeline: WordNet → Flickr → AMT"
Chapter 6  → "Annotation: the multi-stage verification protocol"
Chapter 7  → "Statistics: long-tail category distribution"
Chapter 8  → "Splits and evaluation: top-5 error metric explained"
Chapter 9  → "Baselines: AlexNet 2012 — the breakthrough result"
Chapter 10 → "What it revealed: deep nets >> hand-crafted features"
Chapter 11 → "Impact: 8 years of ILSVRC, transfer learning era"
Chapter 12 → "Complete recap"
```

### AlphaFold 2 (Type F)

```
Title:      Highly accurate protein structure prediction with AlphaFold
Authors:    Jumper et al., Nature 2021
Domain:     Biology / Deep Learning
Paper type: Domain-Science
METHOD_CH:  4  (0-indexed)
RESULTS_CH: 9

Chapter 1  → "Proteins: what they are and why their shape matters"
             (zero ML jargon — pure biology analogy)
Chapter 2  → "The 50-year protein folding problem"
Chapter 3  → "The Bridge: sequence-to-structure as an ML task"
Chapter 4  → "Prior computational methods: energy minimization"
Chapter 5  → "Representing sequences as pair distance matrices"
Chapter 6  → "Evoformer: the triangular attention mechanism"
Chapter 7  → "Structure module: producing 3D coordinates"
Chapter 8  → "Iterative refinement: recycling the prediction"
Chapter 9  → "Training: PDB database + self-distillation"
Chapter 10 → "Scientific validation: CASP14 near-perfect accuracy"
Chapter 11 → "Scientific impact: drug discovery applications"
Chapter 12 → "Limitations: dynamics, complexes, de-novo design"
Chapter 13 → "Complete recap"
```

---

## Final Instruction

> **Output ONLY the complete HTML file. No explanation text before or after. No markdown code fences. The file must open and run correctly in any modern browser by double-clicking the `.html` file — zero setup required.**

**★ Use the Mandatory HTML Shell as your starting point.** Copy the shell verbatim. Fill in:
1. `[PAPER TITLE]` and `[AUTHORS, VENUE]` slots
2. `METHOD_CH` and `RESULTS_CH` constants
3. `CHAPTERS` array — one object per chapter
4. Semantic CSS variables in `:root{}` for this paper's domain

Do not invent a new layout. **The shell IS the layout.**

The finished result should feel like a professor animated the paper specifically for a curious student who is seeing this topic for the very first time.

**Before writing any code, spend one paragraph mentally planning:**
1. Which paper TYPE applies and which chapter structure to use
2. Strictly following the chapter structure isn't necessary. You can add additional chapters if needed for clarity and understanding.
3. Which official paper figures exist and what their layouts are
4. Which extended plot types (curves, heatmaps, scatter, ablation charts) appear and need extended helpers
5. How each figure/plot maps to SVG coordinates within `800×460`
6. What `METHOD_CH` and `RESULTS_CH` index values to set
7. Which colors from the domain-specific palette map to which concepts
8. Which extended panel components (`.db`, `.pb`, `.ab`) are needed

**Then write the code. Do not skip the planning step.**

# Book README Professional Redesign Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a professional GitHub README for the Chinese legal book-writing Skill, with a complete usage guide, a repository-backed MIT badge, and two original visual assets.

**Architecture:** Keep all factual behavior in Markdown and use generated raster images only for atmosphere and conceptual reinforcement. Store project images under `assets/readme/`; the rewritten root `README.md` remains the single user-facing entry point and links to existing Skill, ledgers, sibling repository, and root `LICENSE`.

**Tech Stack:** GitHub Flavored Markdown, GitHub-supported inline HTML, Shields.io static badges, built-in `image_gen`, PNG assets, PowerShell validation.

## Global Constraints

- Preserve `SKILL.md`, `references/`, templates, `LICENSE`, repository name, remote default branch, and existing legal-writing rules.
- Use deep navy, ivory, and restrained copper-gold accents; remain legible in GitHub light and dark modes.
- Do not imply official certification by Hermes, OpenAI, Obsidian, any publisher, court, or regulator.
- Do not place generated text, legal citations, case numbers, logos, watermarks, flags, court insignia, gavels, or scales in images.
- Keep the root MIT `LICENSE` unchanged; add only a README badge linking to `LICENSE`, not a README License section.
- The usage guide must cover preparation, mode selection, invocation, project/ledger setup, chapter drafting, integration, final audit, and common prompt recipes.
- Every image must be stored inside the repository and include meaningful Chinese alt text in README.

## File Map

- Create: `assets/readme/book-banner.png` — wide README hero artwork.
- Create: `assets/readme/book-architecture.png` — long-form architecture conceptual illustration.
- Create: `docs/superpowers/plans/2026-07-30-readme-redesign.md` — this implementation plan.
- Modify: `README.md` — complete professional project homepage and usage guide.

---

### Task 1: Generate and Validate Book Visual Assets

**Files:**
- Create: `assets/readme/book-banner.png`
- Create: `assets/readme/book-architecture.png`

**Interfaces:**
- Consumes: the visual constraints in `docs/superpowers/specs/2026-07-30-readme-redesign.md`.
- Produces: two local PNG paths referenced by `README.md`.

- [ ] **Step 1: Verify both target assets are absent before generation**

Run:

```powershell
@(
  'assets/readme/book-banner.png',
  'assets/readme/book-architecture.png'
) | ForEach-Object { "$_ = $(Test-Path -LiteralPath $_)" }
```

Expected: both paths print `False`.

- [ ] **Step 2: Generate the book Banner with the built-in image tool**

Use this exact prompt:

```text
Use case: stylized-concept
Asset type: ultra-wide GitHub README banner for a Chinese legal book-writing open-source skill
Primary request: create a restrained publishing illustration expressing book-type routing, long-form structure, source integrity, rights awareness, privacy protection, and manuscript integration
Scene/backdrop: abstract clothbound legal monograph, layered chapter dividers, index tabs without text, structured editorial threads connecting sections, quiet archival paper textures
Style/medium: premium academic publishing design, refined contemporary printmaking mixed with subtle digital depth, no photorealistic people
Composition/framing: ultra-wide 3:1 panoramic composition, grounded central book form, safe margins, visually calm
Lighting/mood: authoritative, thoughtful, durable, understated
Color palette: deep navy, ivory, slate blue, restrained copper gold
Constraints: no readable text, no letters, no numbers, no logos, no watermark, no national symbols, no court insignia, no flag, no gavel, no scales of justice
Avoid: fake book titles, fake legal documents, luxury-product advertising, busy stock-art collage, neon colors
```

Save the selected result as `assets/readme/book-banner.png`.

- [ ] **Step 3: Generate the long-form architecture illustration**

Use this exact prompt:

```text
Use case: stylized-concept
Asset type: wide conceptual illustration inside a GitHub README
Primary request: visualize a long-form legal book architecture moving from book type and reader purpose through chapters, verified sources, consistency ledgers, integration, and publication-ready manuscript
Scene/backdrop: left-to-right hierarchy of an abstract book spine, chapter cards, connected source nodes, terminology and cross-reference threads, and a clean bound manuscript; all page content represented by non-readable lines and shapes
Style/medium: sophisticated academic publishing illustration without labels, editorial vector-like precision with subtle paper and cloth texture
Composition/framing: wide 16:9 horizontal structure, clear hierarchy and progression, generous negative space
Lighting/mood: methodical, trustworthy, enduring
Color palette: deep navy, ivory, slate blue, restrained copper gold
Constraints: no readable text, no letters, no numbers, no logos, no watermark, no people, no national symbols, no court insignia, no gavel, no scales of justice
Avoid: fake titles, UI screenshots, dense infographic labels, decorative clutter
```

Save the selected result as `assets/readme/book-architecture.png`.

- [ ] **Step 4: Inspect both images**

Open each asset with the local image viewer at original detail. Confirm:

- the Banner reads as an ultra-wide academic-publishing hero;
- the architecture illustration clearly communicates hierarchy and progression;
- no readable pseudo-text, numbers, logos, watermarks, official insignia, gavel, or scales appear;
- both share the same navy/ivory/copper-gold family.

If one condition fails, regenerate only the failing asset with a targeted correction.

- [ ] **Step 5: Verify the generated files**

Run:

```powershell
Get-Item -LiteralPath `
  'assets/readme/book-banner.png', `
  'assets/readme/book-architecture.png' |
  Select-Object FullName, Length
```

Expected: both files exist and have non-zero `Length`.

- [ ] **Step 6: Commit the approved image assets**

```bash
git add assets/readme/book-banner.png assets/readme/book-architecture.png
git commit -m "Add book README visuals"
```

### Task 2: Rewrite the Book README and Add the Usage Guide

**Files:**
- Modify: `README.md`

**Interfaces:**
- Consumes: `assets/readme/book-banner.png`, `assets/readme/book-architecture.png`, root `LICENSE`, existing templates and references.
- Produces: the public project landing page.

- [ ] **Step 1: Run the pre-change assertions**

Run:

```powershell
$readme = Get-Content -LiteralPath README.md -Raw -Encoding UTF8
@{
  Banner = $readme.Contains('assets/readme/book-banner.png')
  UsageGuide = $readme.Contains('## 使用指南')
  LicenseBadge = $readme.Contains('[![License: MIT]')
} | Format-List
```

Expected before implementation: all three values are `False`.

- [ ] **Step 2: Replace README with the approved information architecture**

The rewritten file must contain, in this order:

```text
Banner
Centered title, English subtitle, one-sentence value proposition
Five badges and compact navigation
为什么使用
四种书型
核心能力
工作流程
来源、版权与隐私边界
快速安装
使用指南
与 Obsidian 配合
Long-form architecture illustration
仓库结构
适用范围
与论文 Skill 的关系
```

Use `<p align="center">` only for the hero, badges, and navigation. Use normal Markdown for all substantive content.

- [ ] **Step 3: Add the exact usage-guide components**

Include:

- an input checklist for reader, primary book type, purpose, approved materials, cutoff date, rights/privacy limits, and delivery;
- a mode table for `POSITION / ARCHITECT / RESEARCH / CHAPTER / INTEGRATE / AUDIT / PUBLISH`;
- one Hermes call and one Codex call;
- links to `assets/templates/book-project-brief.md`, `assets/templates/chapter-card.md`, `assets/templates/source-ledger.md`, `assets/templates/legal-validity-ledger.md`, `assets/templates/case-privacy-ledger.md`, `assets/templates/rights-ledger.md`, and `assets/templates/cross-reference-ledger.md`;
- a Markdown footnote example with `[^S001]`;
- a pending footnote example with `[^待核引注-01]`;
- final-audit link to `assets/templates/book-final-audit.md`;
- a `<details>` section containing prompts for book-type routing, architecture, sample chapter, integration, rights/privacy audit, and publisher adaptation.

- [ ] **Step 4: Add the project MIT badge without a License section**

Use:

```markdown
[![License: MIT](https://img.shields.io/badge/License-MIT-B87333?style=flat-square)](LICENSE)
```

Do not add a `## License` heading. Do not edit `LICENSE`.

- [ ] **Step 5: Add both local images with accessible alt text**

Use repository-relative paths:

```html
<img src="assets/readme/book-banner.png" alt="深蓝、象牙白与铜金构成的法律书稿架构与出版主题横幅" width="100%">
```

```markdown
![从书型定位、章节架构和来源台账到统稿与出版交付的长篇结构示意](assets/readme/book-architecture.png)
```

- [ ] **Step 6: Validate required content and links**

Run:

```powershell
$readme = Get-Content -LiteralPath README.md -Raw -Encoding UTF8
$required = @(
  'assets/readme/book-banner.png',
  'assets/readme/book-architecture.png',
  '## 使用指南',
  'POSITION',
  'PUBLISH',
  '[^S001]',
  '[^待核引注-01]',
  '[![License: MIT]',
  '](LICENSE)'
)
$missing = $required | Where-Object { -not $readme.Contains($_) }
if ($missing) { $missing; exit 1 }
if ($readme.Contains('## License')) { 'Unexpected README License section'; exit 1 }
```

Expected: exit code `0` and no output.

- [ ] **Step 7: Run repository validation**

Run:

```powershell
git diff --check
python -X utf8 "C:\Users\Victor\.codex\skills\.system\skill-creator\scripts\quick_validate.py" .
```

Expected: no diff errors and `Skill is valid!`.

- [ ] **Step 8: Commit the README**

```bash
git add README.md
git commit -m "Redesign book skill README"
```

### Task 3: Final Book Repository Verification

**Files:**
- Verify: `README.md`
- Verify: `LICENSE`
- Verify: `assets/readme/book-banner.png`
- Verify: `assets/readme/book-architecture.png`

**Interfaces:**
- Consumes: Tasks 1 and 2.
- Produces: a clean, push-ready branch.

- [ ] **Step 1: Verify all README local links resolve**

Scan Markdown links and HTML `src` attributes. Resolve each local target relative to repository root or the containing Markdown file. Expected: zero missing targets.

- [ ] **Step 2: Verify the license file remains unchanged**

Run:

```powershell
git diff origin/main -- LICENSE
```

Expected: no output.

- [ ] **Step 3: Verify branch cleanliness and recent commits**

Run:

```powershell
git status -sb
git log -4 --oneline
```

Expected: clean worktree on `codex/improve-book-skill`.

- [ ] **Step 4: Push after the paired paper repository passes its own plan**

```bash
git push origin codex/improve-book-skill
```

Expected: remote branch advances successfully without modifying `main`.

# Session 001 Summary — Baby Brezza Accuracy Checker

## What was built
A single-file HTML/CSS/JS tool (`index.html`) to help parents verify whether their Baby Brezza Formula Pro is dispensing the correct amount of formula powder. Intended for GitHub Pages hosting.

## Core calculation
- **Actual powder dispensed** = (filled bottle weight − empty bottle weight) − (oz × 29.5735 g/fl oz)
- **Expected powder** = oz × g-per-oz for the selected formula
- **% deviation** = (actual − expected) / expected × 100
- **Tolerance**: ±5%, sourced from pediatric literature (Consumer Reports 2024 found ~9% average under-dispensing in the wild)
- The Baby Brezza "oz" setting controls water volume only; powder is dispensed separately

## Non-obvious data model decision
Formula data is stored as **grams of powder per fl oz of water** (not grams per scoop). This was required to handle Kendamil Goat, which uses **1 scoop per 1 fl oz** instead of the standard **1 scoop per 2 fl oz**. All other formulas in the list use the standard ratio. Future formulas with non-standard ratios need the same treatment.

Kendamil Goat: 4.3g scoop × 1 scoop/oz = 4.3 g/oz (commented in code).

## Key research findings incorporated
- Baby Brezza does NOT publish a static settings chart — it's a dynamic lookup tool at babybrezza.com/pages/formula-pro-global-settings-finder (model + country + brand dependent). The tool links there instead of embedding settings.
- The ±5% clinical safety threshold comes from pediatric expert consensus, not FDA regulation.
- Under-dispensing is far more common than over-dispensing (clogged funnel is the #1 cause).
- Cleaning recommendation: every 4 bottles per Baby Brezza's own guidance.
- Safety thresholds: ≥9% deviation triggers an additional warning with health context (hypernatremia for over, caloric deficit for under).

## Features
- Live search combobox (type-to-filter, keyboard nav, ARIA roles)
- 37 formulas across Similac, Enfamil, Gerber, organic/premium, and store brands
- Custom formula option (enter grams/scoop + ratio)
- Result card: status badge, 4 metric tiles, recommendation, severe-deviation warning
- Collapsible methodology box (HTML `<details>`)
- Banners: scale requirement, disclaimer, known Consumer Reports issue

## Code review fixes applied (Session 001)
All issues from a code review were fixed:
1. Negative `actualPowder` now caught with a descriptive error before display
2. Custom scoop ≤ 0 now rejected (prevents `Infinity%` in DOM)
3. `intendedOz ≤ 0` now caught with a specific error
4. Keyboard Enter on combobox now calls selection function directly (no more `new Event('mousedown')`)
5. Combobox has full ARIA: `role="combobox"`, `aria-expanded`, `aria-controls`, `aria-activedescendant`
6. All `<label>` elements have `for` attributes
7. Setting limit edge cases handled ("already at Setting 1/9, contact support")
8. Calculate button has `type="button"`
9. Re-focusing the formula input after a selection no longer resets the list
10. Single `selectFns[]` array replaces dual parallel index systems for keyboard nav
11. `.combo-clear` has `:focus` outline; global button styles scoped to `.btn-primary`

## Bug fix post-review (Session 001)
Step list formatting was broken — bold `<strong>` tags inside `display: flex` list items were each becoming separate flex items, creating large gaps between words. Fixed by wrapping each `<li>`'s text content in a `<span>` so all content stays as one flex child.

## Repo setup
- GitHub repo: `nichtremper/baby-brezza-calibrator`
- `screenshots/` added to `.gitignore`
- Intended for GitHub Pages hosting (enable on `main` branch in repo settings)

## File location
`/Users/nichtremper/git/baby-brezza-calibrator/index.html` — single file, no build step, no dependencies.

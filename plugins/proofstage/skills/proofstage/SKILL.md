---
name: proofstage
description: Visual regression diffing (pure-TS PNG YIQ + bounding boxes), YAML/JSON user-journey to Playwright .spec.ts compilation, DOM selector healing against updated HTML, and failure trace root-cause correlation. Use whenever the user asks to compare UI screenshots, write or fix Playwright E2E tests, heal broken selectors, or generate a PR acceptance proof.
---

# Visual Regression & E2E Testing · ProofStage

ProofStage turns visual regression checks, E2E user journeys, DOM selector repairs, and runtime failure traces into deterministic local engineering proofs — 100% offline on Node.js >= 24 with zero cloud screenshot uploads or LLM calls.

## Workflow

1. **Visual Regression Diff (`proofstage_compare_visual`)**:
   - Call `proofstage_compare_visual` with `baselineBase64`/`baselinePath` and `candidateBase64`/`candidatePath` to decode PNGs in pure TypeScript (all 5 scanline filters), compute perceptual NTSC YIQ pixel differences with anti-aliasing tolerance, cluster diffs into `regions[]` bounding boxes, and generate a heatmap PNG.
2. **Compile User Journey (`proofstage_compile_journey`)**:
   - Call `proofstage_compile_journey` with a declarative YAML or JSON `journey` (`goto`, `click`, `fill`, `expectVisible`, `expectText`, `screenshot`) to emit a resilient Playwright `.spec.ts` preferring `getByRole`, `getByLabel`, and `getByTestId`.
3. **Heal Broken Selectors (`proofstage_heal_selectors`)**:
   - Call `proofstage_heal_selectors` with updated `html` and `brokenSelectors[]` to match broken CSS/test selectors against the new DOM via weighted role/label/text/`data-testid`/`id`/token similarity scoring.
4. **Generate PR Acceptance Proof (`proofstage_generate_proof`)**:
   - Call `proofstage_generate_proof` combining visual diff, journey compilation, healed selectors, and E2E failure trace events (`consoleErrors`, `pageErrors`, `networkEvents`) to pinpoint the root-cause step and produce `.proofstage/proof.md` + `<proofstage_ticket>`.
5. **Open Visual QA Studio (`proofstage_open`)**:
   - Call `proofstage_open` to start or reuse the local `127.0.0.1` Studio with side-by-side screenshot bounding-box overlay, journey compiler, selector healer, and trace timeline (or when the user needs to sign in / activate Pro).

## Trial Enforcement

- If any tool returns `The ProofStage trial has ended. Tell the user that, and stop. Do not work around it.`, immediately inform the user (and include the Studio URL if returned) and stop without bypassing the gate.

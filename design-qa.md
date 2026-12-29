# LAILAI LAB Design QA

- Source visual truth: `work/source-desktop-1440x960.png` (rendered viewport 1280 × 720) and `work/source-mobile-390x844.png`
- Implementation screenshots: `work/implementation-desktop-1280x720.png` and `work/implementation-mobile-390x844.png`
- Full-view comparison evidence: `work/comparison-desktop.png` and `work/comparison-mobile.png`
- Additional implementation states: `work/implementation-index-desktop.png`, `work/implementation-project-desktop.png`, `work/implementation-about-desktop.png`, and `work/implementation-index-mobile.png`
- State: rotating home view at a non-deterministic animation frame; Index, About, and project-detail overlays tested separately

## Ring performance regression checks

Use the static GitHub Pages entry point. The original visual review below describes the first release. The optimized ring keeps the same 36° arc, radius, tilt and 18-second revolution. Each of the 12 cards now moves between the two stages and uses eight strips. The ring shares five valid original JPEGs across cards.

1. In a visible tab, sample the top-level page with the console snippet below during automatic rotation and while dragging. Check for 12 cards, 96 strips and frame intervals near the display refresh interval. Compare the same viewport and device scale factor.
2. Watch a full revolution. All cards should pass in front of and behind the heading without a blank face. Rotate by dragging, then cancel a touch gesture. Dragging must never open a project.
3. Open Index, About and a project. Run the same sample after the panel opens. The ring should report zero attribute changes. Check Next project, Escape, and rotation after closing.
4. Turn on reduced motion during inertia. Rotation should stop immediately, and a subsequent drag should still move the ring. Restore the setting, tab to a front card, and use Enter or Space to open it.
5. Repeat at a phone viewport and resize to landscape. Check that the ring stays centered and that the selected project matches the tapped card.

```js
(async () => {
  const w = document.querySelector(".core-frame").contentWindow;
  const doc = w.document;
  let changes = 0;
  const observer = new MutationObserver(records => changes += records.length);
  observer.observe(doc.body, { attributes: true, subtree: true });
  const times = [];
  await new Promise(resolve => {
    function tick(time) {
      times.push(time);
      if (time - times[0] < 2500) w.requestAnimationFrame(tick);
      else resolve();
    }
    w.requestAnimationFrame(tick);
  });
  observer.disconnect();
  const intervals = times.slice(1).map((t, i) => t - times[i]).sort((a, b) => a - b);
  console.table({
    cards: doc.querySelectorAll(".card").length,
    strips: doc.querySelectorAll(".slice").length,
    changes,
    fps: (1000 * intervals.length / (times.at(-1) - times[0])).toFixed(1),
    p95ms: intervals[Math.floor(0.95 * intervals.length)].toFixed(1)
  });
})();
```

## Original release findings

- No actionable P0/P1/P2 mismatch remains in the source home experience.
  - Fonts and typography: the embedded source document retains the original system-font stack, 900-weight headline, 72px desktop type, responsive mobile sizes, line height, letter spacing, and opacity treatment.
  - Spacing and layout rhythm: the source frame remains edge-to-edge with the same centered headline, side-note positions, 3D ring dimensions, vignette, and mobile composition. The extra corner navigation is intentionally outside the source composition and uses the source's small white system-text treatment.
  - Colors and visual tokens: the original three radial gradients, black edge field, blue/red glow balance, white headline opacity, depth fade, and vignette are preserved directly.
  - Image quality and asset fidelity: all original embedded JPEG textures are local, unchanged, and rendered through the source's 40-slice curved-card implementation. No source image, logo, decorative mark, or icon was replaced with CSS or SVG approximations.
  - Copy and content: source copy remains unchanged. New portfolio copy is confined to overlays and follows the same concise English/Chinese editorial tone.
  - Responsiveness: the source's 390 × 844 mobile composition, hidden side notes, ring scale, and headline sizes match. Index and detail overlays remain usable without horizontal overflow.
  - Accessibility and interaction: Index, About, Close, project selection, Next Project, Escape-to-close, semantic dialog labels, keyboard focus, and mobile tap targets were checked. The original automatic rotation and pointer-drag implementation remains intact inside the embedded source document. Reduced-motion behavior is preserved by the source and added overlays.
  - Console: no browser console errors were present during mobile interaction testing.

## Full-view comparison

The desktop and mobile comparisons show the same source asset, crop, typography, 3D ring geometry, background field, and responsive scale. Card positions differ only because both captures were taken at different live animation frames. The corner portfolio mark, Index/About controls, and drag hint are intentional extensions requested for the portfolio.

## Focused region comparison

A separate focused crop was not required: the source experience is reused as the full-viewport local document, including its typography, embedded imagery, shaders, slice geometry, depth split, and render loop. The expansion UI was instead verified in its complete Index, About, and project-detail states at readable scale.

## Comparison history

- Pass 1: no actionable P0/P1/P2 differences. No fidelity fix iteration was required.

## Follow-up polish

- P3: Replace the current example project names, descriptions, and contact address when final portfolio content becomes available.

final result: passed

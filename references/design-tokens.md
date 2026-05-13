# Mesa Design Tokens — Complete CSS Block

Paste this inside a `<style>` tag or CSS file as the foundation for any Mesa interface.

```css
@import url('https://fonts.googleapis.com/css2?family=Inter+Tight:wght@400;500;600;700&family=Inter:wght@400;500;600&display=swap');

:root {
  /* ── Backgrounds ── */
  --bg:           #FAF8F4;
  --bg-elevated:  #FFFFFF;
  --surface:      #F4F1EC;
  --surface-warm: #F7F2EA;

  /* ── Ink / Text ── */
  --ink-1: #15110C;   /* primary */
  --ink-2: #4A4339;   /* secondary */
  --ink-3: #8A8275;   /* tertiary / meta */
  --ink-4: #C4BDB1;   /* faint / disabled */

  /* ── Borders ── */
  --line:        rgba(20,16,12,0.08);
  --line-strong: rgba(20,16,12,0.14);

  /* ── Brand — vibrant orange ── */
  --brand:       #FF7A00;
  --brand-hover: #FF8A1F;
  --brand-press: #E66B00;
  --brand-soft:  #FFE9D5;
  --brand-ink:   #2D1804;

  /* ── Accents ── */
  --warm-yellow: #FFC93A;
  --warm-red:    #E63946;
  --leaf:        #5E8A3A;

  /* ── Radii ── */
  --r-xs:   8px;
  --r-sm:  12px;
  --r-md:  18px;
  --r-lg:  24px;
  --r-xl:  32px;
  --r-2xl: 44px;
  --r-pill: 999px;

  /* ── Shadows (warm-tinted) ── */
  --shadow-xs:    0 1px 2px rgba(20,16,12,0.04);
  --shadow-sm:    0 2px 8px rgba(20,16,12,0.05), 0 1px 2px rgba(20,16,12,0.04);
  --shadow-md:    0 8px 28px rgba(20,16,12,0.06), 0 2px 6px rgba(20,16,12,0.04);
  --shadow-lg:    0 20px 60px rgba(20,16,12,0.08), 0 4px 12px rgba(20,16,12,0.04);
  --shadow-brand: 0 12px 36px rgba(255,122,0,0.28);
  --shadow-float: 0 24px 70px -10px rgba(20,16,12,0.18), 0 8px 18px -6px rgba(20,16,12,0.08);

  /* ── Typography ── */
  --ff-display: "Inter Tight", "Inter", -apple-system, BlinkMacSystemFont, "SF Pro Display", system-ui, sans-serif;
  --ff-body:    "Inter", -apple-system, BlinkMacSystemFont, "SF Pro Text", system-ui, sans-serif;
  --ff-mono:    "JetBrains Mono", "SF Mono", ui-monospace, Menlo, monospace;

  /* ── Motion ── */
  --ease-out:    cubic-bezier(0.2, 0.7, 0.2, 1);
  --ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1);
  --d-fast: 180ms;
  --d-med:  320ms;
  --d-slow: 520ms;
}

/* ── Reset ── */
*, *::before, *::after { box-sizing: border-box; }
html, body { margin: 0; padding: 0; }

body {
  font-family: var(--ff-body);
  background: var(--bg);
  color: var(--ink-1);
  -webkit-font-smoothing: antialiased;
  text-rendering: optimizeLegibility;
  font-feature-settings: "cv11","ss01","ss03";
  overflow-x: hidden;
}

button, input, textarea, select { font-family: inherit; color: inherit; }
button { cursor: pointer; border: none; background: none; padding: 0; }
a { color: inherit; text-decoration: none; }
::selection { background: var(--brand); color: white; }

/* ── Scrollbar ── */
::-webkit-scrollbar { width: 10px; height: 10px; }
::-webkit-scrollbar-thumb { background: rgba(20,16,12,0.12); border-radius: 999px; }
::-webkit-scrollbar-thumb:hover { background: rgba(20,16,12,0.2); }

/* ── Focus ring ── */
:focus-visible { outline: 2px solid var(--brand); outline-offset: 2px; border-radius: 4px; }

/* ── Keyframes ── */
@keyframes float-up {
  from { opacity: 0; transform: translateY(14px); }
  to   { opacity: 1; transform: translateY(0); }
}
@keyframes slide-in-right {
  from { transform: translateX(100%); }
  to   { transform: translateX(0); }
}
@keyframes fade-in {
  from { opacity: 0; }
  to   { opacity: 1; }
}
@keyframes pulse-soft {
  0%, 100% { transform: scale(1); }
  50%       { transform: scale(1.04); }
}

/* ── Stagger Entry ── */
.stagger > * { opacity: 0; animation: float-up 0.7s var(--ease-out) forwards; }
.stagger > *:nth-child(1) { animation-delay: 0.05s; }
.stagger > *:nth-child(2) { animation-delay: 0.12s; }
.stagger > *:nth-child(3) { animation-delay: 0.19s; }
.stagger > *:nth-child(4) { animation-delay: 0.26s; }
.stagger > *:nth-child(5) { animation-delay: 0.33s; }
.stagger > *:nth-child(6) { animation-delay: 0.40s; }
.stagger > *:nth-child(7) { animation-delay: 0.47s; }
.stagger > *:nth-child(8) { animation-delay: 0.54s; }

/* ── Layout ── */
.app { position: relative; z-index: 1; min-height: 100vh; }
.container { max-width: 1280px; margin: 0 auto; padding: 0 28px; }
@media (max-width: 860px) { .container { padding: 0 18px; } .hide-mobile { display: none !important; } }

/* ── Ambient background ── */
.ambient {
  position: fixed; inset: 0; pointer-events: none; z-index: 0;
  background:
    radial-gradient(60% 50% at 80% 0%,  rgba(255,201,58,0.18), transparent 70%),
    radial-gradient(50% 40% at 10% 30%, rgba(255,122,0,0.10),  transparent 70%),
    radial-gradient(70% 60% at 50% 110%,rgba(255,122,0,0.08),  transparent 70%);
}

/* ── Glass ── */
.glass {
  background: rgba(255,253,250,0.72);
  backdrop-filter: saturate(180%) blur(22px);
  -webkit-backdrop-filter: saturate(180%) blur(22px);
  border: 1px solid rgba(255,255,255,0.6);
  box-shadow: inset 0 1px 0 rgba(255,255,255,0.6), 0 6px 20px rgba(20,16,12,0.06);
}

/* ── Typography utilities ── */
.t-display {
  font-family: var(--ff-display);
  font-weight: 600;
  letter-spacing: -0.035em;
  line-height: 0.96;
}
.t-mono { font-family: var(--ff-mono); font-feature-settings: "ss01"; }
.num { font-variant-numeric: tabular-nums; font-feature-settings: "tnum"; }
.section-eyebrow {
  font-family: var(--ff-mono);
  font-size: 11px; letter-spacing: 0.16em;
  text-transform: uppercase; color: var(--brand); font-weight: 500;
}

/* ── Buttons ── */
.btn {
  display: inline-flex; align-items: center; justify-content: center; gap: 10px;
  height: 48px; padding: 0 22px; border-radius: var(--r-pill);
  font-weight: 500; font-size: 15px; letter-spacing: -0.005em;
  transition: transform var(--d-fast) var(--ease-out),
              background var(--d-fast) var(--ease-out),
              box-shadow var(--d-fast) var(--ease-out);
  white-space: nowrap;
}
.btn:hover  { transform: translateY(-1px); }
.btn:active { transform: translateY(0); }

.btn-primary   { background: var(--brand); color: white; box-shadow: var(--shadow-brand); }
.btn-primary:hover { background: var(--brand-hover); box-shadow: 0 16px 44px rgba(255,122,0,0.34); }
.btn-secondary { background: var(--ink-1); color: white; }
.btn-secondary:hover { background: #2A241D; }
.btn-ghost     { background: rgba(20,16,12,0.04); color: var(--ink-1); }
.btn-ghost:hover { background: rgba(20,16,12,0.07); }
.btn-glass {
  background: rgba(255,255,255,0.7); backdrop-filter: blur(20px);
  color: var(--ink-1); border: 1px solid rgba(255,255,255,0.7); box-shadow: var(--shadow-sm);
}
.btn-glass:hover { background: rgba(255,255,255,0.85); }

.btn-lg   { height: 56px; padding: 0 28px; font-size: 16px; }
.btn-sm   { height: 36px; padding: 0 14px; font-size: 13px; }
.btn-icon { width: 44px; padding: 0; }

/* ── Card ── */
.card {
  background: var(--bg-elevated); border-radius: var(--r-lg);
  box-shadow: var(--shadow-sm);
  transition: transform var(--d-med) var(--ease-out), box-shadow var(--d-med) var(--ease-out);
}

/* ── Input ── */
.input {
  height: 44px; padding: 0 16px;
  background: var(--surface); border: 1px solid transparent;
  border-radius: var(--r-sm); font-size: 14px;
  transition: all var(--d-fast) var(--ease-out); width: 100%;
}
.input:focus {
  outline: none; background: var(--bg-elevated);
  border-color: var(--brand); box-shadow: 0 0 0 4px rgba(255,122,0,0.12);
}

/* ── Chip ── */
.chip {
  display: inline-flex; align-items: center; gap: 6px;
  height: 30px; padding: 0 12px; background: var(--surface);
  border-radius: var(--r-pill); font-size: 12.5px; font-weight: 500;
  color: var(--ink-2); letter-spacing: -0.005em;
}

/* ── Divider ── */
.divider { height: 1px; background: var(--line); }

/* ── Food Art (CSS gradient placeholders) ── */
.food-art { position: relative; overflow: hidden; border-radius: inherit; }
.food-art::before {
  content: ""; position: absolute; inset: 0;
  background:
    radial-gradient(70% 60% at 50% 45%, var(--art-1, #FFB266), transparent 65%),
    radial-gradient(45% 45% at 65% 60%, var(--art-2, #FF7A00), transparent 70%),
    radial-gradient(30% 30% at 40% 35%, var(--art-3, #FFD89E), transparent 80%),
    linear-gradient(135deg, #FFF3E2, #FFE6CC);
}
.food-art::after {
  content: ""; position: absolute; inset: 0;
  background: repeating-linear-gradient(135deg, transparent 0 6px, rgba(255,255,255,0.04) 6px 7px);
  mix-blend-mode: overlay;
}
.food-art .label {
  position: absolute; bottom: 10px; left: 12px;
  font-family: var(--ff-mono); font-size: 10px; letter-spacing: 0.06em;
  text-transform: uppercase; color: rgba(45,24,4,0.55); z-index: 2;
}

/* Food Art variants */
.food-art.citrus { --art-1: #FFD24A; --art-2: #E68A00; --art-3: #FFE99A; }
.food-art.tomato { --art-1: #FF8A6B; --art-2: #D8341E; --art-3: #FFC1AE; }
.food-art.berry  { --art-1: #FF6B8A; --art-2: #C8285B; --art-3: #FFAAC2; }
.food-art.green  { --art-1: #B6E08A; --art-2: #5E8A3A; --art-3: #DCEEC5; }
.food-art.cream  { --art-1: #FFE3B0; --art-2: #E8A547; --art-3: #FFF1D6; }
.food-art.choco  { --art-1: #B17A57; --art-2: #5A3520; --art-3: #D8AE8C; }
.food-art.matcha { --art-1: #CFE08E; --art-2: #7BA436; --art-3: #E5F0BD; }
.food-art.purple { --art-1: #C9A6F0; --art-2: #6B3FA8; --art-3: #E5D1F7; }
```

# Portfolio Demo 10 — Command Deck (Mission Control Analytics Redesign)

Serial **10**. This is a complete redesign that **replaces the previous same-template version** of this serial. Live: https://noraalamsiyam7.github.io/portfolio-3d-10-command-deck/

## NEW concept
Founder/consultant **Mahmudul Karim, Dhaka**, presented as a **mission-control analytics dashboard**: live status bar, KPI telemetry, charts, an operations board, a Dhaka→world node map and an alerts feed. All numbers, projects and alerts are fictional and labelled **DEMO**.

## Platform / vibe
Single self-contained `index.html`. Dark navy ops console, cyan/amber accents, monospace numerals, status lights. No external assets, fonts or images: CSS + inline SVG + canvas only.

## 3D scene
Genuine animated 3D hero visual (additional to the charts, which remain), custom canvas 3D projection (no library needed, so nothing to fail loading): a **holographic point-globe** — a rotating dotted sphere (Fibonacci distribution, painter-sorted, depth-faded point size/alpha) with atmosphere glow, soft shadow base, **three glowing orbit rings** with orbiting satellites, city markers (Dhaka highlighted in amber) and dashed glowing arcs with travelling pulses from Dhaka to London/Dubai/Tokyo/Sydney, plus a scanline sweep. Pointer move adds parallax tilt. The globe fills its panel on desktop and phone (clamp height, no clipping/gap).

- **DPR capped at 2** for crisp high-resolution rendering without GPU/battery waste (charts too).
- Fewer sphere points on small screens (520 vs 980).
- `prefers-reduced-motion`: one static frame; count-ups and chart animation also settle instantly.
- Pauses when off-screen (IntersectionObserver); resizes via ResizeObserver + window resize.
- Graceful fallback: if canvas is unavailable the panels and copy still read cleanly.

## Modules
- Top status bar: status lights + **live Dhaka clock** (JS, Asia/Dhaka)
- Sticky header + WhatsApp CTA
- 3D holographic globe hero panel ("LIVE FEED · GLOBAL OPS")
- **KPI tiles** with JS count-up (demo revenue/orders/stock accuracy/alerts)
- **Canvas bar chart + line chart** drawn in JS, animated, responsive resize, devicePixelRatio-aware
- Operations table with status pills and progress bars
- Dhaka/world dots panel (inline SVG dotted map with dashed routes)
- Alerts feed with ACK buttons
- Engagements (Ops Audit / Systems Build / Fractional COO), 4-step process
- Report/WhatsApp CTA panel, footer with DEMO labelling, sticky mobile CTA

## Interaction
Live clock, KPI count-up, animated charts, alert acknowledge, 3D pointer parallax, anchor navigation.

## Phone rules
Viewport meta; no horizontal overflow/clipping at 360–390px (`overflow-x:hidden`, fluid wrap, KPI 2-col → 4-col, panels stack, table fits with compact mono cells); 16px+ body; 48px+ tap targets (ACK, nav, sticky CTA 56px); sticky mobile CTA; `prefers-reduced-motion` respected; canvas DPR capped at 2 with fewer points on small screens.

## Signature wow moment (masterpiece pass)
**Grab the planet, watch the deck tick.** The holographic globe drags to rotate with flick inertia and polar tilt (horizontal drag, vertical page scroll preserved). Every ~2.8s a KPI **live-ticks** upward (revenue/orders/accuracy — never the alert count) with a cyan flash and ▲ amount glyph, while the un-ACKed critical alert pulses red and pings. Ticks pause when the KPI section is off-screen or the tab is hidden; reduced-motion stops ticks, pulse and drag-spin, leaving labelled values static.

## Replace-demo checklist
- [ ] Real name, role, photo/branding
- [ ] Real KPI numbers, chart data, operations and alerts (or wire to a real data source)
- [ ] Real engagements, process and pricing if shown
- [ ] WhatsApp placeholder `8801000000000` → real number (all links)
- [ ] Remove DEMO badges/copy and "demo telemetry" labels
- [ ] Meta title/description + social preview image

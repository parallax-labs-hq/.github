# Pathway themes

How the shared palette leans by **track** (what the course is about) and how
much **edge** a design carries by **grade band** (who it is for). Use this file
to place any new course, product, page or mascot.

Base brand: [`vela/docs/brand.md`](https://github.com/parallax-labs-hq/vela/blob/main/docs/brand.md).
Nothing here overrides it: the palette, fonts and accessibility rules stay the
same everywhere.

## 1. Rules that never change

- **One palette.** Cyan `#22d3ee` → Purple `#a78bfa` → Magenta `#f472d0` on
  Night `#0f1020`. A lean changes **emphasis**, never the colors or their order.
- **The gradient always runs cyan → purple → magenta.** A lean may use one
  *segment* of it (cyan → purple, or purple → magenta), still in order.
- **Team colors keep their meaning:** BLUE = cyan, PURPLE = purple, RED =
  magenta. Every team indicator is icon + label + color.
- **Severity keeps its own warm scale** (slate, amber, orange, coral red), so
  "critical" never reads as the RED team, even on a Security-leaning page.
- **Never color alone.** Text contrast meets WCAG AA on every background.
- **Motion and transparency are optional.** Respect
  `prefers-reduced-motion` and `prefers-reduced-transparency` at every level.

## 2. The pathway is the gradient

The course pathway reads left to right along the gradient:

| Step | Track | Sits on the gradient | Team-scale lean |
|---|---|---|---|
| 1 | Computer Science Principles (e.g. AP CSP) | Cyan start, full gradient balanced | None (foundation) |
| 2 | Networking (e.g. AP Networking) | Cyan → purple segment | BLUE ↔ PURPLE |
| 3 | Cybersecurity (e.g. AP Cybersecurity) | Purple → magenta segment | Toward RED (magenta) |

### Course site colors (2026-12-16)

Each course's student site takes one stop of the pathway gradient, in order (the middle-school feeder ECS gets the whole gradient). Gradients are always written as arrows with every stop's percentage, e.g. `#hex (0%) → #hex (N%) → #hex (100%)` (parallax 2026-12-17):

| Step | Course site | Lean (`--lean`, `--lean-2`) |
|---|---|---|
| MS feeder | ECS (Exploring Computer Science, grade 8) | OFFICIAL GRADIENT (parallax 2026-12-17, saturated pass): the entire brand gradient, saturated, `#00d4f0 (0%) → #9d4dff (55%) → #ff2bd6 (100%)` (`linear-gradient(90deg, #00d4f0 0%, #9d4dff 55%, #ff2bd6 100%)`): cyan → purple → pink, the whole pathway before it narrows. Replaces the first pick `#22d3ee (0%) → #a78bfa (55%) → #f472d0 (100%)`, which read under-saturated next to the art. Gadget accent brass `#d8a24a`. Use it in CSS, art prompts, labs and handouts. |
| 1 | AP CSP | OFFICIAL GRADIENT (parallax 2026-12-17, saturated pass): `#00d4f0 (0%) → #1aa8ff (50%) → #5b4cff (100%)` (`linear-gradient(90deg, #00d4f0, #1aa8ff 50%, #5b4cff)`): cyan → sky → indigo (points toward AP Networking). Replaces `#22d3ee (0%) → #38bdf8 (50%) → #6366f1 (100%)`, which read under-saturated next to the art. Accent `#22d3ee`, second `#3b82f6`. Use it in CSS, art prompts, labs and handouts. |
| 2 | AP Networking | OFFICIAL GRADIENT (parallax 2026-12-17, saturated pass): `#3b8cff (0%) → #9b30ff (50%) → #b026ff (100%)` (`linear-gradient(90deg, #3b8cff, #9b30ff 50%, #b026ff)`), replacing the under-saturated `#60a5fa (0%) → #8b5cf6 (50%) → #a855f7 (100%)`: blue → violet → vivid purple (the cyan-to-purple pathway step). Accent `#a78bfa`, second `#8b5cf6`. Use it in CSS, art prompts, labs and handouts. |
| 3 | AP Cybersecurity | OFFICIAL GRADIENT (parallax 2026-12-17; kept after the saturation pass): `#d949f5 (0%) → #f831f7 (67%) → #fc4db7 (100%)` (`linear-gradient(90deg, #d949f5, #f831f7 67%, #fc4db7)`): pink just past purple → neon sign pink (sampled from the hero's AUTHORIZED sign) → a soft warm pink. Accent `#f831f7`, highlight `#fe7ffe`; true red `#f43f5e` only on red-team elements. Use it in CSS, art prompts, labs and handouts. |

### Integrated Math courses (DRAFT, 2026-12-31, waiting for parallax)

The three math courses share one look: dark room, graph paper, chalk-white line work, Lexend headings, and chalk yellow `#ffe08a` for the one plotted point. Each course has its own curve and its own in-order part of the palette. High school, so edge level 2. Style guides: parallax-labs.org/brands/integrated-math-1/ (Math 2 and Math 3 follow the same page).

| Course | Curve | Draft gradient |
|---|---|---|
| Integrated Math 1 | Straight line | `#2dd4f0 (0%) → #6ea8ff (55%) → #a78bfa (100%)` |
| Integrated Math 2 | Parabola | `#6ea8ff (0%) → #a78bfa (50%) → #d36bf0 (100%)` |
| Integrated Math 3 | Wave | `#a78bfa (0%) → #e46bf0 (55%) → #ff6fc0 (100%)` |

**Team colors (parallax 2026-12-17).** Red team and blue team sit outside the brand palette and are used only for team things (team switch, red/blue dividers, team modes, lab team materials). Team red: base `#ba0021` (on dark screens `#d10a2e`). Team blue: base `#005a9c` (on dark screens `#0a6fc2`, text and thin lines `#3b94e8`). Never use them as a course color. Scope so far: course sites and lab team materials; the Vela platform still uses the "Team colors keep their meaning" rule above until parallax says otherwise.

Red vs blue lives inside the labs (team colors and icons), not in the course
colors. Course art (hero, title, board backgrounds) follows the same stops.

### Track leans

| | Networking | Cybersecurity |
|---|---|---|
| Dominant | Cyan, with blue undertones | Magenta |
| Secondary | Purple | Purple |
| Accent (hard offset shadows, SFX lettering, stamps) | Cyan | Magenta |
| Gradient for headings and buttons | cyan → purple | purple → magenta |
| Feel | Connected, flowing, infrastructure | Watchful, high-stakes, adversarial |
| Example art | Cool circuit tunnels, server rows | Walls of screens, magenta and red light |

Implementation tokens (CSS custom properties):

```css
/* --lean-primary is also the accent for hard offset shadows and SFX lettering */

/* Networking lean */
--lean-primary: #22d3ee;
--lean-secondary: #a78bfa;
--lean-gradient: linear-gradient(90deg, #22d3ee, #a78bfa);

/* Cybersecurity lean */
--lean-primary: #f472d0;
--lean-secondary: #a78bfa;
--lean-gradient: linear-gradient(90deg, #a78bfa, #f472d0);
```

A page that spans tracks (a lab home page, an org profile) uses the **full**
gradient and may lean toward the track it features most.

## 3. The edge dial (grade band)

Edginess is a **dial, not a switch**. It rises with grade band, the same way
the gradient moves along the pathway. Each level adds to the one before it.

| Level | Audience | Backgrounds | Surfaces | Art | Imagery and tone |
|---|---|---|---|---|---|
| 0 | TK–5 | Light or soft mid-tones; full palette, soft and bright | Rounded cards, thin outlines | Bright, friendly illustration | Warm, playful, friendly shapes. Nothing dark or threatening. |
| 1 | Middle school (6–8) | Some darker surfaces allowed | Cards with a colored top edge | Playful illustration with some darker scenes | Mischievous, not menacing (e.g. a cheeky robot mascot). Humor over danger. |
| 2 | High school | Night canvas, near-black "room" | Panels drawn as screens: title bar, thin border, faint scanlines, mono labels | Course board art used as-is, full color, never filtered or stretched | Full cyberpunk at the edge of space: the SOC rooms and monitor walls in the course art. Still classroom-appropriate. |
| 3 | Parallax Labs / Vela | Same as level 2 | Same as level 2; the page reads as a wall of live SOC screens | Same as level 2 | Outside tools built for high school and up. The top of the dial. |

Dial tokens (suggested defaults):

| Token | L0 | L1 | L2 | L3 |
|---|---|---|---|---|
| Canvas | light | light or Night | Night / room `#08080f` | Night / room `#08080f` |
| Screen title bar + top edge in lean color | no | optional | yes | yes |
| Scanline opacity | 0 | 0 | 0.025 | 0.025 |
| Blurred glow, glass blur | never | never | never | never |

**The SOC wall, not neon.** At levels 2–3 the page looks like the operations
rooms in the course art: a dark room lit by its screens. Panels are screens
(title bar, mono labels, thin border, the TEST dashed / LIVE solid rules).
Light comes from the art and the screen content itself, not from blurred
glows or frosted glass, which read as cheesy. Art is used clean: original
colors, original aspect ratio (crop with `cover`, never stretch), only
darkened with a gradient where text sits on top. No comic-print effects
(halftone, ink outlines, caption boxes): the art's quality comes from the
artists who shaped it, and the site doesn't imitate a comic book.

**Broad brands stay calm.** A brand that covers all grades (TK–12 and its
stakeholders) stays at level 0–1 as a whole. The edgy layer is
applied per course or grade band inside it, never to the umbrella brand.

## 4. Placing something new

1. **Pick the track** → choose the lean (section 2). Spanning several tracks →
   full gradient.
2. **Pick the audience** → set the dial (section 3). Mixed audiences → the
   lowest band that will see it.
3. **Check the fixed rules** (section 1): palette order, team meaning, icon +
   label, contrast, reduced motion.
4. **Name art by track.** Background art file names start with the course or
   track they belong to, so the pairing is obvious
   (e.g. `networking-…-bg.webp`, `cybersecurity-…-bg.webp`).

## 5. Applied

| Thing | Track lean | Dial |
|---|---|---|
| parallax-labs.org | Full gradient, leaning Cybersecurity (features Vela) | 3 |
| Vela dashboard | Full gradient; team colors carry meaning | 3 |
| High school course boards | By course (table in section 2) | 2 |

Open question: whether Computer Science Principles should lean anywhere, or
stay the balanced foundation. Decided by parallax.

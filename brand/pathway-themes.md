# Pathway themes

How the shared palette leans by **track** (what the course is about) and how
much **edge** a design carries by **grade band** (who it is for). Use this file
to place any new course, product, page or mascot.

Base brand: [`vela/docs/brand.md`](https://github.com/parallax-labs-vela/vela/blob/main/docs/brand.md).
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

| Level | Audience | Backgrounds | Texture | Line and shadow | Imagery and tone |
|---|---|---|---|---|---|
| 0 | TK–5 | Light or soft mid-tones; full palette, soft and bright | None | Soft rounded shapes, thin outlines | Warm, playful, friendly shapes. Nothing dark or threatening. |
| 1 | Middle school (6–8) | Some darker surfaces allowed | Light halftone | Bolder outlines, small offset shadows | Mischievous, not menacing (e.g. a cheeky robot mascot). Humor over danger. |
| 2 | High school | Night canvas, ink-black panels | Halftone dots, posterized art | Heavy ink outlines, hard offset shadows | Full cyberpunk at the edge of space, drawn like an indie comic: panels, caption boxes, SFX lettering, collage cut from course art. Still classroom-appropriate. |
| 3 | Parallax Labs / Vela | Same as level 2 | Same as level 2 | Same as level 2 | Outside tools built for high school and up. The top of the dial. |

Dial tokens (suggested defaults):

| Token | L0 | L1 | L2 | L3 |
|---|---|---|---|---|
| `--stroke` (ink outline) | 0–1px | 2px | 4px | 4px |
| `--drop` (hard offset shadow) | 0 | 4px | 8px | 8px |
| Halftone dot opacity | 0 | 0.08 | 0.13 | 0.13 |
| Blurred glow, glass blur | never | never | never | never |

**Comic print, not neon.** At every level, depth comes from ink outlines,
flat color, halftone and hard offset shadows (no blur). Blurred glows and
frosted glass read as cheesy and are not used. Art is posterized to the
palette, inked, and halftoned; collage pieces get an ink border and a hard
shadow.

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
stay the balanced foundation. Decided by milo.

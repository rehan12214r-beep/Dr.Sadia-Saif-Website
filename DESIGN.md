# Design System Specification: High-End Dental Editorial

## 1. Overview & Creative North Star: "The Clinical Atelier"
This design system moves away from the sterile, rigid layouts typical of medical software and toward a "Clinical Atelier" aesthetic. It treats dental care as both a high-precision science and a luxury service. The Creative North Star is **The Digital Curator**: a system that uses expansive whitespace, intentional asymmetry, and layered depth to guide the patient through a journey that feels calm, authoritative, and bespoke.

We break the "template" look by utilizing high-contrast typography scales and overlapping elements that violate the traditional grid, suggesting a level of craftsmanship and attention to detail that mirrors a premium dental procedure.

---

## 2. Colors: Tonal Depth & The "No-Line" Rule
The palette is anchored in **Deep Teal (`primary`)** for authority and **Soft Gold (`secondary`)** for premium warmth. 

### The "No-Line" Rule
**Explicit Instruction:** Traditional 1px solid borders for sectioning are strictly prohibited. Boundaries must be defined solely through background color shifts or subtle tonal transitions. For example, a `surface-container-low` section should sit directly against a `surface` background to define its edge.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers—like stacked sheets of fine paper. 
- **Surface (`#fbf9f9`)**: The base canvas.
- **Surface-Container-Lowest (`#ffffff`)**: Used for elevated cards or interactive "hero" modules.
- **Surface-Container-High (`#e9e8e7`)**: Used for inset decorative elements or secondary sidebars.

### The "Glass & Gradient" Rule
To avoid a flat, "out-of-the-box" feel:
- **Glassmorphism:** Use semi-transparent surface colors (e.g., `surface` at 80% opacity) with a `backdrop-blur` of 12px-20px for floating navigation bars or modal overlays.
- **Signature Textures:** Apply a subtle linear gradient (from `primary` to `primary-container`) on large CTAs or Hero backgrounds to provide a "soul" and visual depth that flat hex codes cannot achieve.

---

## 3. Typography: Editorial Authority
The system utilizes **Plus Jakarta Sans** (interpreting the Poppins/Kanit hybrid request) to provide a modern, geometric, yet highly legible editorial feel.

*   **Display (3.5rem - 2.25rem):** High-contrast, bold weights. Used for value propositions and "Hero" moments. Tight letter spacing (-0.02em).
*   **Headline (2rem - 1.5rem):** Authoritative and clean. Used to introduce service categories (e.g., "Cosmetic Dentistry").
*   **Title (1.375rem - 1rem):** Semi-bold. Used for card headers and functional section titles.
*   **Body (1rem - 0.75rem):** Generous line height (1.6) for maximum readability. This is the "Trust" layer of the system.
*   **Label (0.75rem - 0.6875rem):** All-caps with increased letter spacing (+0.05em) for metadata or small eyebrow text.

---

## 4. Elevation & Depth: Tonal Layering
We convey hierarchy through **Tonal Layering** rather than structural lines.

### The Layering Principle
Depth is achieved by "stacking" surface tiers. Place a `surface-container-lowest` card on a `surface-container-low` section. This creates a soft, natural lift that mimics the way light hits physical objects.

### Ambient Shadows
When a "floating" effect is required (e.g., a primary booking card), use **Ambient Shadows**:
- **Blur:** 30px to 60px.
- **Opacity:** 4% - 8%.
- **Color:** Use a tinted version of `on-surface` (Deep Charcoal) rather than pure black to keep the "medical clean" look.

### The "Ghost Border" Fallback
If a border is absolutely necessary for accessibility (e.g., an input field), use a **Ghost Border**: the `outline-variant` token at 15% opacity. **Never use 100% opaque borders.**

---

## 5. Components: Refined Interaction

### Buttons (The "Jewel" Elements)
*   **Primary:** A gradient fill from `primary` to `primary_container`. Roundedness: `lg` (1rem). No border.
*   **Secondary:** `surface-container-lowest` fill with a `secondary` (Gold) text color.
*   **Tertiary:** No fill. `label-md` typography with a subtle gold underline that expands on hover.

### Input Fields
Avoid the "boxed" look. Use a `surface-container-low` background with a bottom-only `outline` (Ghost Border style). On focus, transition the background to `surface-container-lowest` and the bottom border to `primary`.

### Cards & Lists (Line-Free Layouts)
*   **Rule:** Forbid divider lines. Use vertical white space (32px - 48px) to separate list items. 
*   **Medical Cards:** Use the `xl` (1.5rem) roundedness scale. Content should be padded heavily (24px - 32px) to signify "premium space."

### Specialized Medical Components
*   **The Treatment Timeline:** A vertical track using `secondary_fixed` (Gold) dots, connected by a 2px `surface-variant` line (at 20% opacity).
*   **Comparison Slider:** For "Before & After" dental results, use a minimal glass handle with a `backdrop-blur`.

---

## 6. Do’s and Don’ts

### Do:
*   **Do** use asymmetrical layouts where text is left-aligned and imagery overlaps the container edges.
*   **Do** use "Deep Teal" for high-action areas and "Soft Gold" for celebratory or "premium" accents.
*   **Do** prioritize "Breathing Room." If a section feels crowded, double the padding.

### Don't:
*   **Don't** use 1px solid black or grey borders to separate content.
*   **Don't** use standard "drop shadows" (small blur, high opacity).
*   **Don't** use pure black (#000000) for body text; always use the `on-surface` Charcoal (`#1b1c1c`) to maintain a soft, premium feel.
*   **Don't** use sharp corners. Every interactive element must utilize the `md` to `xl` roundedness scale.
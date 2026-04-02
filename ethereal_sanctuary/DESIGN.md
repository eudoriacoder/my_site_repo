# Design System: Ethereal Sanctuary (心语泉)

## 1. Overview & Creative North Star: "The Digital Sanctuary"
This design system is not a utility tool; it is a restorative environment. The Creative North Star is **"The Digital Sanctuary"**—an editorial-inspired, high-end experience that mimics the calming effect of high-quality tactile paper and light-filled architectural spaces. 

To move beyond "standard" UI, this system rejects the rigid constraints of a flat grid. We utilize **intentional asymmetry**, **overlapping editorial layouts**, and **tonal depth** to create a sense of organic growth. Every interaction should feel like a deep breath—intentional, soft, and unhurried. 

---

## 2. Colors: Tonal Healing
The palette uses "Healing Macaron" tones, but moves beyond candy-brights into sophisticated, muted hues that ensure accessibility and psychological calm.

### Core Palette (Material-Derived)
- **Primary (Mint Vitality):** `#296654` (On-Primary: `#c5ffe9`) — Used for grounding elements and core actions.
- **Secondary (Sakura Softness):** `#75525b` (Container: `#ffd1dc`) — Used for emotional highlights and personal reflections.
- **Tertiary (Sky Clarity):** `#2c5f87` (Container: `#a1d1fe`) — Used for cognitive restructuring and logic-based tasks.
- **Background:** `#f7f6f3` — A warm, off-white "cream" that reduces eye strain compared to pure white.

### The "No-Line" Rule
**Strict Mandate:** 1px solid borders are prohibited for sectioning or containment. 
Boundaries must be defined through:
1.  **Background Shifts:** Use `surface-container-low` (`#f1f1ee`) sections against a `surface` (`#f7f6f3`) background.
2.  **Tonal Transitions:** Defining an area by shifting from a solid color to a very soft gradient.

### Glass & Gradient Signature
To achieve a bespoke feel, utilize **Glassmorphism** for floating headers or navigation bars. Use `surface_container_lowest` at 70% opacity with a `24px` backdrop-blur. 
*Signature Polish:* Main CTAs should feature a subtle linear gradient from `primary` to `primary_dim` to provide "soul" and depth.

---

## 3. Typography: Editorial Authority
We pair the geometric precision of **Plus Jakarta Sans** with the humanist warmth of **Manrope**.

| Level | Token | Font Family | Size | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Display** | `display-lg` | Plus Jakarta Sans | 3.5rem | Hero emotional states |
| **Headline**| `headline-md` | Plus Jakarta Sans | 1.75rem| Section entries |
| **Title**   | `title-lg` | Manrope | 1.375rem| Card headers |
| **Body**    | `body-lg` | Manrope | 1.0rem | Journaling & long-form |
| **Label**   | `label-md` | Plus Jakarta Sans | 0.75rem| Meta-data & Tags |

**Editorial Strategy:** Use `display-lg` with generous negative letter-spacing (-0.02em) for a premium, custom-type look. Pair large headlines with `body-lg` to create a high-contrast hierarchy that guides the eye naturally.

---

## 4. Elevation & Depth: Tonal Layering
We do not use structural lines. We use physics.

- **The Layering Principle:** Stack surfaces to create depth. A note-taking card (`surface-container-lowest`) sits atop a workspace area (`surface-container-low`), which sits on the global background (`surface`). This "sheet-on-sheet" approach creates a tactile, premium feel.
- **Ambient Shadows:** Shadows are reserved for active "floating" states (e.g., a dragged note). Use `on-surface` at 6% opacity with a `blur: 40px` and `spread: -5px`. The shadow must feel like a soft glow of light, never a dark edge.
- **The "Ghost Border" Fallback:** If a boundary is required for accessibility, use `outline-variant` at 15% opacity. It should be felt, not seen.

---

## 5. Components: Softness & Intention

### Roundedness Scale
All interactive elements must adhere to the **Round-Full** philosophy to maintain an approachable, "healing" aesthetic.
- **Cards/Containers:** `xl` (3rem) for parent containers; `lg` (2rem) for nested cards.
- **Buttons/Inputs:** `full` (9999px) for a pill-shaped, friendly profile.

### Primitive Styling
*   **Buttons:**
    *   *Primary:* Gradient fill (`primary` to `primary_dim`), white text, `full` radius.
    *   *Secondary:* `secondary_container` fill with `on_secondary_container` text. No border.
*   **Input Fields:** Use `surface_container_highest` as a background. On focus, transition the background color to `primary_container` rather than adding a heavy stroke.
*   **Cards:** Forbid divider lines. Use `spacing-6` (2rem) to separate internal content.
*   **Selection Chips:** Use `full` radius. Unselected: `surface_variant`. Selected: `tertiary_container` with a soft ambient shadow.

### App-Specific Components
*   **The "Mood Cloud":** A floating, glassmorphic chip used to tag emotional states, using a 10% opacity version of the color (Mint, Pink, or Blue) to indicate the "energy" of the note.
*   **The "Focus Well":** A large `surface_container_low` area with `xl` corners designed to house the primary cognitive restructuring exercise, separating it visually from the rest of the UI.

---

## 6. Do's and Don'ts

### Do
*   **DO** use whitespace as a functional tool. If in doubt, double the padding (use `spacing-12` or `16`).
*   **DO** use asymmetrical layouts for journaling prompts—place text to the left and reflective imagery or quotes overlapping to the right.
*   **DO** ensure text contrast meets WCAG AA standards, especially when using Sakura Pink or Sky Blue backgrounds.

### Don't
*   **DON'T** use 100% black (`#000000`). Use `on_surface` (`#2e2f2d`) for a softer, premium feel.
*   **DON'T** use sharp 90-degree corners anywhere. It breaks the "Sanctuary" psychology.
*   **DON'T** use standard "Drop Shadows" from generic UI kits. All shadows must be ambient and tinted by the surface color.
*   **DON'T** use dividers. If two items need separation, use a background color shift or more whitespace.
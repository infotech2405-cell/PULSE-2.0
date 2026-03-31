```markdown
# Design System Strategy: High-Velocity Kineticism

## 1. Overview & Creative North Star: "The Neon Pulse"
This design system moves beyond the generic "fitness tracker" aesthetic to embrace **The Neon Pulse**. For a teenage demographic, the UI must feel alive, reactive, and aspirational. We are moving away from static, boxy layouts toward a **Kinetic Editorial** style. 

The North Star is defined by **Intentional Asymmetry** and **Layered Depth**. We don't just display data; we stage it. By using a sophisticated dark palette punctuated by high-frequency "electric" accents, we create a sense of momentum. The interface should feel like a high-end digital cockpit—minimalist yet powerful, using breathing room (whitespace) to make the high-energy primary colors feel earned rather than overwhelming.

---

## 2. Colors & Tonal Architecture
The palette is rooted in a deep, nocturnal blue to provide maximum contrast for our "energy" tokens.

*   **Primary (`#6bff8f`):** The "Pulse." Use this for success states, active progress, and primary actions. It is high-chroma to drive dopamine hits upon workout completion.
*   **Secondary (`#699cff`):** The "Flow." Used for supplemental data, instructional elements, and secondary interactive states.
*   **Surface Hierarchy:** We utilize a "Subtractive Depth" model.
    *   **Background (`#060e20`):** The base canvas.
    *   **Surface-Container-Low (`#091328`):** Use for large structural groupings.
    *   **Surface-Container-Highest (`#192540`):** Use for interactive cards to make them "pop" against the void.

### The "No-Line" Rule
**Strict Mandate:** Designers are prohibited from using 1px solid borders to define sections. Separation must be achieved through background shifts. For example, a `surface-container-low` card sitting on a `surface` background provides enough contrast to be accessible without the "cheap" look of a stroke.

### The "Glass & Gradient" Rule
To elevate the app from "standard" to "premium," use **Glassmorphism** for floating elements (like the Bottom Navigation or Header). 
*   **Effect:** Apply `surface-variant` at 60% opacity with a `20px` backdrop-blur. 
*   **Gradients:** Use a subtle linear gradient from `primary` to `primary_container` for hero CTAs to add "soul" and dimension.

---

## 3. Typography: Lexend & Manrope
We use a dual-font system to balance "Athletic Energy" with "Readability."

*   **Headlines (Lexend):** A geometric sans-serif that feels expansive and modern. Use `display-lg` (3.5rem) for "Big Number" moments (e.g., Daily Step Count) to create an editorial, high-impact feel.
*   **Body (Manrope):** A highly functional sans-serif for instructional text and labels. It maintains clarity even at `body-sm` (0.75rem) on small mobile screens.
*   **The Hierarchy Rule:** Always pair a `headline-lg` with a `body-md` in `on-surface-variant` color. The high contrast in scale and color creates a professional, "designed" look that prevents the UI from looking like a template.

---

## 4. Elevation & Depth
Depth in this system is a result of **Tonal Layering**, not just shadows.

*   **The Layering Principle:** Stack containers to create hierarchy. 
    *   *Example:* A `surface-container-highest` card (the active workout) should sit on top of a `surface-container-low` section (the daily overview).
*   **Ambient Shadows:** For floating elements, use a shadow with a 32px blur, 12px Y-offset, and 6% opacity. The shadow color must be a tinted navy (from the `surface` palette), never pure black.
*   **Ghost Borders:** If a boundary is required for accessibility, use the `outline-variant` token at **15% opacity**. This creates a "suggestion" of a border that feels integrated into the glass-like surface.

---

## 5. Components

### Large Action Buttons (CTAs)
*   **Style:** Fully rounded (`rounded-full`). 
*   **Primary:** `primary` background with `on-primary` text. Use a 1.7rem padding on the X-axis (`spacing-5`).
*   **Interaction:** On tap, scale the button down to 96% to provide tactile, "squishy" feedback favored by younger users.

### Kinetic Cards
*   **Rule:** Forbid divider lines. Use `spacing-4` (1.4rem) to separate internal content.
*   **Visuals:** Data visualizations within cards (like heart rate graphs) should use the `tertiary` (`#7de9ff`) color to distinguish "Health Data" from "Actionable Buttons."

### Bottom Navigation
*   **Style:** A "Floating Dock" rather than a pinned bar.
*   **Appearance:** `surface-container-highest` at 80% opacity with a heavy backdrop blur. Roundedness: `xl` (1.5rem).
*   **Icons:** Use 24px stroke icons. Active states should glow using a subtle outer glow (4px blur) of the `secondary` color.

### Data Visuals (Progress)
*   **The "Thick Stroke" Rule:** Circular progress bars should use a 12px stroke width with `rounded` caps. 
*   **Track:** The background track of the progress bar should be `surface-variant` at 30% opacity, creating a "hollow" neon tube effect.

---

## 6. Do’s and Don’ts

### Do:
*   **Use Intentional Asymmetry:** Align a headline to the left but place the "View All" link floating in the center-right to create visual interest.
*   **Embrace Large Type:** Let the numbers be the hero. A teenager should be able to see their "Minutes Active" from three feet away.
*   **Use the Spacing Scale:** Stick strictly to the `spacing` tokens (e.g., `2.75rem` for section margins) to ensure a rhythmic, professional "breath" throughout the app.

### Don't:
*   **Don't use 100% White Text for everything:** Use `on-surface` (`#dee5ff`) for primary text and `on-surface-variant` (`#a3aac4`) for secondary info. This reduces eye strain in dark mode.
*   **Don't use hard corners:** Every interactive element must have at least a `md` (0.75rem) corner radius. Sharp corners feel "corporate" and "stiff."
*   **Don't overcrowd:** If a screen feels full, increase the background spacing. Premium design is defined by what you leave out.
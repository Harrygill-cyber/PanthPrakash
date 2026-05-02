# Design System Document

## 1. Overview & Creative North Star: "The Golden Chronicle"

This design system is built to transform historical and cultural narratives into a high-end editorial digital experience. The **Creative North Star** is "The Golden Chronicle"—a philosophy that treats every screen like a premium, limited-edition publication.

To move beyond the "template" look, this system rejects rigid, boxed-in grids in favor of **intentional asymmetry** and **layered depth**. We evoke authority through high-contrast typography scales and a palette that mirrors the transition from dusk to night. The UI should feel like a curated gallery: spacious, breathing, and deeply intentional. Elements are allowed to overlap (e.g., cards breaking the hero section's boundary) to create a sense of physical layering and sophisticated movement.

---

## 2. Colors: Depth and Illumination

The palette is anchored by the deep, resonant tones of a twilight sky (`primary`) and the luminous, metallic warmth of a sacred sanctuary (`secondary` and `tertiary`).

### Color Roles
*   **Primary (`#001736`) & Primary Container (`#002b5b`):** The foundation. Use these for deep, immersive backgrounds that provide the necessary contrast for gold accents.
*   **Secondary (`#745b00`) & Secondary Fixed (`#ffe089`):** The "Gold" scale. These are used sparingly for calls to action, highlights, and critical cultural icons.
*   **Surface Hierarchy:** We utilize `surface` (#faf9fe) through `surface_container_highest` (#e3e2e7) to define importance without relying on lines.

### The "No-Line" Rule
Designers are prohibited from using 1px solid borders to define sections. Boundaries must be established through **background color shifts** (e.g., a `surface_container_low` section transitioning into a `surface` section) or subtle tonal gradients.

### Signature Textures & Glassmorphism
*   **The Golden Glow:** Use subtle radial gradients transitioning from `primary` to `primary_container` in large background areas to provide a sense of "visual soul."
*   **Atmospheric Glass:** Floating navigation bars or search overlays should use `surface` colors at 70-80% opacity with a `20px` backdrop blur. This ensures the hero imagery—like the golden temple at dusk—remains the focus while maintaining legibility.

---

## 3. Typography: Editorial Authority

The system uses a high-contrast pairing of **Newsreader** (Serif) and **Manrope** (Sans-Serif) to balance traditional heritage with modern clarity.

*   **Display & Headlines (Newsreader):** These are the "Voices" of the system. Large, serifed, and authoritative. Use `display-lg` (3.5rem) for hero titles to command attention immediately.
*   **Titles & Body (Manrope):** The "Curator." Clean, geometric, and highly legible. Manrope provides a functional counterpoint to the decorative nature of the serifs.
*   **Labeling:** Small-caps or generous letter-spacing should be applied to `label-md` to provide a "museum label" aesthetic for metadata.

---

## 4. Elevation & Depth: Tonal Layering

Rather than traditional drop shadows, this design system achieves hierarchy through the **Layering Principle**.

*   **Surface Stacking:** Create a natural lift by placing a `surface_container_lowest` card on a `surface_container_low` background. The subtle shift in hex value creates a "soft lift."
*   **Ambient Shadows:** Where a "floating" effect is mandatory, use an extremely diffused shadow: `box-shadow: 0 20px 40px rgba(0, 27, 54, 0.08);`. Note the use of a tinted `on-surface` color (Navy) rather than neutral grey to maintain tonal harmony.
*   **The Ghost Border:** If a boundary is required for accessibility, use the `outline_variant` token at **15% opacity**. This creates a "suggestion" of a border without breaking the editorial flow.

---

## 5. Components

### Navigation Bar
*   **Structure:** Centered logo with asymmetrical navigation links.
*   **The Search Icon:** A minimalist stroke-based icon using `secondary_fixed`. On interaction, it expands into a full-width `surface_variant` search bar with a backdrop blur.
*   **State:** Fixed at the top with a transition from transparent to a glassmorphic `primary_container` (80% opacity) upon scroll.

### Hero Section
*   **Imagery:** Large, high-resolution background of the golden temple at dusk.
*   **Overlay:** A subtle linear gradient (`primary` at 40% opacity to 0%) to ensure text legibility.
*   **Call to Action:** Two-button hierarchy. Primary uses `secondary_fixed` with `on_secondary_fixed` text; Secondary uses a "Ghost Border" style.

### Feature Cards
*   **Forbid Dividers:** Do not use lines to separate content.
*   **Asymmetrical Overlap:** Cards should "hover" over the seam between the Hero and the following section, breaking the horizontal plane.
*   **The Iconography:** Icons should be enclosed in a `primary_fixed` circular container or appear as standalone gold (`secondary`) strokes.
*   **Content:** Headline in `title-lg` (Manrope) for a clean, modern feel.

### Buttons
*   **Primary:** `secondary_fixed` background. Roundedness at `md` (0.375rem) to maintain a balance between organic and structured.
*   **Tertiary:** No background. Text in `secondary_fixed` with a 2px underline that appears on hover.

---

## 6. Do’s and Don'ts

### Do
*   **Do** use generous whitespace (80px–120px) between major sections to let the cultural content breathe.
*   **Do** use "Optical Centering"—manually adjust elements that look off-center due to serif flourishes.
*   **Do** use deep navy (`primary`) as the primary canvas for gold (`secondary`) text to ensure high-contrast accessibility (WCAG AA).

### Don't
*   **Don't** use 100% black. Always use `primary` or `on_surface` for dark text to maintain the "Midnight Blue" aesthetic.
*   **Don't** use standard "Material Design" shadows. They feel too "app-like" for a high-end editorial site.
*   **Don't** clutter the navigation. Use a "Mega Menu" or "More" dropdown to keep the top-level clean and authoritative.
*   **Don't** use high-contrast dividers. Let the background color shifts do the heavy lifting.
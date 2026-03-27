```markdown
# Design System Strategy: Corporate Cyber-Professional

## 1. Overview & Creative North Star: "The Digital Vault"
This design system is engineered to move beyond the generic "SaaS Dashboard" aesthetic. Our Creative North Star is **"The Digital Vault"**—a visual metaphor for security, high-density intelligence, and premium structural integrity. 

We reject the "flat" web. Instead, we utilize **Intentional Asymmetry** and **Tonal Depth** to guide the eye. By breaking the rigid, centered grid in favor of weighted left-aligned compositions and overlapping "glass" layers, we signal to the user that this is a sophisticated tool for professionals, not a consumer template. We achieve "Cyber-Professional" not through neon tropes, but through precision, atmospheric lighting, and high-contrast editorial typography.

## 2. Color Architecture & Surface Logic
The palette is rooted in a deep charcoal foundation, utilizing a "Cold-to-Electric" spectrum.

### The "No-Line" Rule
Traditional 1px solid borders are strictly prohibited for sectioning. Structural boundaries must be defined through **Background Color Shifts**. 
*   **Example:** A `surface-container-low` (#1A1C20) sidebar sitting against a `surface` (#111318) main canvas. 
*   **Why:** Hard lines create visual noise in high-density data environments. Tonal shifts create "breathing" separation.

### Surface Hierarchy & Nesting
Treat the UI as a physical stack of semi-translucent materials.
*   **Base Layer:** `surface` (#111318) - The primary canvas.
*   **Secondary Level:** `surface-container` (#1E2024) - Use for main content areas.
*   **Tertiary Level (The Interactive Layer):** `surface-container-high` (#282A2E) - Use for cards or elements that require immediate user focus.
*   **Lowest Level:** `surface-container-lowest` (#0C0E12) - Reserved for "sunken" utility areas like footer bars or inactive search inputs.

### The "Glass & Gradient" Rule
To elevate a "Cyber-Professional" feel, main CTAs and floating modals should use a **Signature Texture**:
*   **Gradients:** Use a subtle linear transition from `primary` (#A4E6FF) to `primary-container` (#00D1FF) at 135°. This provides a "lit-from-within" glow that flat hex codes cannot replicate.
*   **Glassmorphism:** For floating panels, use `surface-container-highest` at 70% opacity with a `20px` backdrop-blur. This keeps the user anchored in the marketplace context while they perform a sub-task.

## 3. Typography: The Editorial Engine
We utilize a dual-font system to balance "High-End Editorial" with "Technical Utility."

*   **Display & Headlines (Manrope):** This is our "Brand Voice." Use `display-lg` (3.5rem) and `headline-md` (1.75rem) with tighter letter spacing (-0.02em) to create an authoritative, architectural feel.
*   **UI & Data (Inter):** All titles, body, and labels use Inter. Its neutral, geometric nature ensures readability at high densities.
*   **Strict Weight Hierarchy:** 
    *   **Titles:** Semibold (600) for high scannability.
    *   **Body:** Regular (400) for long-form data.
    *   **Labels:** Medium (500) at `label-sm` (0.6875rem) in all-caps with +0.05em tracking for a "coded" professional look.

## 4. Elevation & Depth: Tonal Layering
In this system, light is the primary architect, not shadow.

*   **The Layering Principle:** Depth is achieved by placing a "lighter" surface on a "darker" background. For example, a `surface-bright` header on a `surface` body provides a natural lift.
*   **Ambient Shadows:** If a floating element (like a dropdown) requires a shadow, use a large blur (32px) at 6% opacity using a tinted shadow: `rgba(0, 209, 255, 0.15)`. This mimics the glow of a screen rather than a physical drop shadow.
*   **The "Ghost Border" Fallback:** If a border is required for accessibility, it must be an `outline-variant` (#3C494E) at **15% opacity**. It should feel felt, not seen.

## 5. Components: Precision Primitives

### Cards & Data Containers
*   **Forbid Dividers:** Do not use lines to separate header from body. Use a `spacing-4` (0.9rem) gap or a slight color shift to `surface-container-highest`.
*   **Styling:** Use `md` (0.375rem) corner radius. Apply a `px` width ghost border for a sharp, machined edge.

### Buttons (The "Pulse" of the UI)
*   **Primary:** Gradient fill (`primary` to `primary-container`). White text (`on-primary-fixed`). No border.
*   **Secondary:** Ghost style. `outline` border at 20% opacity. Text in `primary-fixed-dim`.
*   **Tertiary:** Transparent background. `label-md` typography. Use for low-emphasis actions like "Cancel" or "View All."

### Input Fields
*   **State:** Default state uses `surface-container-highest`. 
*   **Focus State:** The border transitions to 100% opacity `primary-container` (#00D1FF) with a subtle 2px outer "aura" of the same color at 10% opacity.

### Data Density Tables
*   **Rows:** Alternate between `surface` and `surface-container-low` instead of using horizontal rules.
*   **Status Chips:** Use `secondary-container` for neutral status and `error_container` for alerts. Keep the text `on-secondary-container` for a low-contrast, professional "integrated" look.

## 6. Do’s and Don’ts

### Do:
*   **Use Asymmetric Margins:** Give your "Display" text more breathing room on the left than the right to create an editorial layout.
*   **Layer Surfaces:** Think of the UI as a stack of 3D planes.
*   **Respect the "Aura":** Use the blue `primary-container` only for high-value actions or active states.

### Don’t:
*   **Use Pure Black:** #000000 is forbidden. It kills the depth of the charcoal layers.
*   **Use Rounded Corners > 12px:** We are building a professional tool, not a consumer social app. Keep corners crisp (`md` or `sm`).
*   **Use 100% Opaque Dividers:** They clutter the "Digital Vault" and disrupt the flow of data. Use white space (`spacing-8`) instead.
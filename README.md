# Robust-Morphing-Drop-down
This is a repository for a drop-down menu that can be easily implemented into any website by sacrificing some performance everytime. It looks really cool, fits anywhere, has the coolest animations etc. Check it out and use it for free. (Partially vibe coded)

# Robust Morphing Dropdown
A high-fidelity custom selection UI element featuring fluid morphing paths, hardware-accelerated gravity animations, and dynamic physical collisions.
This component is built to be a robust, drop-in replacement for traditional <select> elements on production websites. It is built using vanilla CSS variables, supports multiple isolated instances out-of-the-box, integrates smoothly into standard HTML <form> pipelines, and is highly optimized for touch and click interactions.
## 🚀 Key Features
 * **Elastic Morph Seams:** Changes border radius configurations fluidly, fusing the header seamlessly with the expanding dropdown panel.
 * **Simulated Physical Gravity:** Uses custom accelerating curves to simulate realistic downward arrow falls on opening, followed by a vertical bounce on collision.
 * **Fluid Edge Gradient Blurs:** Smooth, modern fade masks on the top and bottom scroll boundaries to prevent content from cutting off abruptly.
 * **Auto Click-Outside Dismissal Smart page listener captures outside tap coordinates and safely retracts active dropdowns.
 * **No global styling footprint:** Styled components are tightly scoped under the .morph-dropdown class namespace, ensuring clean, non-destructive integration with your existing CSS.
 * **Native <form> integration:** Features hidden input fields that sync selections instantly, ensuring native compatibility with server-side form submission.
## 📂 Project Directory Structure

```text
├── index.html   # Component structure and layout wrapper (linked with CDN Tailwind CSS)
├── styles.css   # Animation timelines, cubic-beziers, and CSS theme tokens
└── script.js    # Decoupled component controller, layout math, and event pipeline
```

## ⚡ Integration Guide
To place the morphing dropdown directly into your project:
### Step 1: Insert HTML Structure
Paste this structure where you want the dropdown to appear. Make sure to define unique name and data-value attributes to send the correct payload to your backend.

```html
<div class="morph-dropdown" data-placeholder="Select an Option">
    <input type="hidden" name="custom-input-name" value="">
    <div class="morph-trigger">
        <span class="morph-trigger-text">Select an Option</span>
        <div class="morph-icon-container">
            <svg class="morph-icon-faller morph-action-icon" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"></path>
            </svg>
            <svg class="morph-icon-closer morph-action-icon" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"></path>
            </svg>
        </div>
    </div>
    <div class="morph-panel">
        <div class="morph-scrollbar-mask"></div>
        <div class="morph-blur-top"></div>
        <div class="morph-viewport">
            <div class="morph-item" data-value="database_val_1">Option Label 1</div>
            <div class="morph-item" data-value="database_val_2">Option Label 2</div>
            <div style="height: var(--morph-blur-height);"></div>
        </div>
        <div class="morph-blur-bottom"></div>
    </div>
</div>
```

### Step 2: Reference Style and Logic assets
Place your script tag at the bottom of the <body> element and link your stylesheet inside the <head> tag.

```html
<link rel="stylesheet" href="styles.css">
<script src="script.js"></script>
```

## 🎨 Advanced Customization Matrix
### Global Custom Properties
The dropdown uses highly swappable CSS custom variables declared under the .morph-dropdown root. You can easily modify these in styles.css to fit your design language:

| CSS Variable Name | Purpose | Recommended Range / Value Type |
| :--- | :--- | :--- |
| --morph-bg-color | Color of the dropdown list background | hex, rgb, or hsl (e.g., #1e293b) |
| --morph-text-color | Typographic color of list item options | hex, rgb, or hsl (e.g., #e2e8f0) |
| --morph-accent-color | Primary brand accent for trigger, scrollbar, and selections | hex, rgb, or hsl (e.g., #8b5cf6) |
| --morph-hover-bg | Highlight overlay applied when hovering over choices | Solid color or alpha transparency gradient |
| --morph-menu-max-height | Restricts physical menu height before scrolling triggers | Pixel values (e.g., 300px to 500px) |
| --morph-fall-duration | Time span of gravity fall animation timeline | Floating-point seconds (e.g., 0.6s to 1s) |

## 🛠️ Developer API
### Listening for Changes in JavaScript
The dropdown dispatches a standard CustomEvent named 'change' on the container element whenever a user selects a new option. The event.detail payload contains both the human-readable text and the database value:

```javascript
document.querySelector('.morph-dropdown').addEventListener('change', (event) => {
    const { value, text } = event.detail;
    console.log(`Database Value Changed to: ${value}`);
    console.log(`Readable Text Changed to: ${text}`);
});
```

### Multiple Instances Style Overriding
To deploy custom variations of the dropdown on the same page, simply pass different inline styles to override the CSS variable tokens. No need to duplicate style definitions:

```html
<!-- Green Variant -->
<div class="morph-dropdown" style="--morph-accent-color: rgb(16 185 129); --morph-hover-bg: rgba(52, 211, 153, 0.15);">...</div>
<!-- Orange Variant -->
<div class="morph-dropdown" style="--morph-accent-color: rgb(249 115 22); --morph-hover-bg: rgba(251, 146, 60, 0.15);">...</div>
```

## ⚖️ Technical Animation Breakdown
### Gravity Physics simulation
Unlike traditional uniform linear animations, the gravity dropdown uses a dual-staged physics curve layout:
 1. **Gravity Descent:** The arrow's translation is controlled by cubic-bezier(0.6, 0, 0.9, 0.6). This model has a slow entry speed but highly aggressive final acceleration, simulating real free-fall kinetics.
 2. **Elastic Impact:** On collision, the dropdown panel applies the impact-stretch class at exactly 650ms. The scale modification is driven by cubic-bezier(0.34, 1.56, 0.64, 1.05), which introduces vertical spring compression/expansion upon impact before settling.

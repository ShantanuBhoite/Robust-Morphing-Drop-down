# Robust Morphing Dropdown

The Robust Morphing Dropdown is a high-fidelity, drop-in selection UI component designed to replace boring, traditional HTML select elements with an engaging, tactile experience. Built with pure CSS transitions and lightweight vanilla JavaScript, it blends physics-inspired animations with production-ready form reliability.

This component is completely self-contained and styled under an isolated CSS namespace, ensuring it can be integrated into any existing website layout without style bleed or JavaScript conflicts.

> **Note:** This is a repository for a drop-down menu that can be easily implemented into any website by sacrificing some performance everytime. It looks really cool, fits anywhere, has the coolest animations etc. Check it out and use it for free. *(Partially vibe coded)*

---

## 🚀 Key Features

### 1. Elastic Seam Morphing
When opened, the dropdown header fluidly transforms its bottom corners from fully rounded to sharp. This structural change visually fuses the header triggers with the expanding panel below, creating the illusion of a single, morphing physical object.

### 2. Gravity-Accelerated Fall Animation
Unlike flat, linear transitions, the dropdown icon uses an accelerating gravity curve (ease-in kinetics). When clicked, the arrow free-falls downwards, gaining speed realistically before disappearing at the exact moment of impact.

### 3. Tactile Impact Stretch
To give the interface physical weight, the expanding option panel triggers a subtle squash-and-stretch bounce animation right as the falling arrow hits the base. This spring-like rebound mimics realistic collision physics.

### 4. Dynamic Fall-Path Scaling
The Javascript engine automatically measures the exact height of your scrollable options on the fly. It sets this measurement as a CSS variable, ensuring the falling arrow terminates its descent perfectly at the bottom boundary, whether the list contains 3 items or 15.

### 5. Edge-Glow Gradient Blurs
To prevent scrolling options from cutting off harshly, the viewport features dynamic top and bottom gradient fades. The top fade intelligently registers scroll positions, fading in only when you scroll down to maintain clean visual depth.

### 6. HTML Form & Backend Ready
The dropdown houses a native hidden input element that mirrors the custom selection's value. This ensures it remains instantly compatible with native HTML form submissions and database models.

### 7. Global Instance Isolation & Multi-Instance Support
Every dropdown initialized is fully self-contained. You can duplicate the HTML markup across a page as many times as you like; they will operate independently, and selecting an option in one will automatically close any other open dropdown on the page.

### 8. Intuitive Auto-Dismiss
Includes a global event listener that monitors click targets. If a user taps anywhere outside an open dropdown, the component safely and cleanly retracts itself to prevent layout clutter.

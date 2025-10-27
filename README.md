# 🎨 Flex Image Gallery (SCSS Version)

A beautiful, minimal **flexbox-based image gallery** built with **SCSS** — featuring smooth hover transitions and dynamic resizing using `flex-grow`.

---

## 🚀 Features
- Built entirely with **HTML + SCSS**
- Uses **nested SCSS syntax** for cleaner, structured code
- **Smooth hover animation** with `flex-grow` and a custom cubic-bezier easing
- Responsive full-width layout
- Background images perfectly centered and cover each section

---

## 🧩 How It Works

Each `<section>` inside the `<main>` container is a flex item.  
By default, all sections have equal width (`flex-grow: 1`).  
On hover, the selected section expands smoothly (`flex-grow: 2`).

The transition is defined using a **custom cubic-bezier curve** for a more natural animation:
```scss
transition: all 0.5s cubic-bezier(0.075, 0.82, 0.165, 1);

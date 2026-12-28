# maya.lin
# PromptCraft — AI Website Builder

**PromptCraft** is a single-file, browser-based AI website builder that transforms natural language prompts into responsive, production-ready HTML websites styled with Tailwind CSS. Built with a modern split-screen IDE interface, it lets you generate, iteratively refine, preview across devices, and export complete web pages in seconds.

---

## Features

- **Natural Language Generation:** Describe any website in plain English and generate a complete, responsive HTML document using the Gemini API (`gemini-3-flash-preview`).
- **Iterative Refinement:** Ask for tweaks to the currently loaded site (e.g., *"Change the primary color to emerald green"* or *"Add a pricing section"*) while preserving existing layout and content.
- **Split-Screen IDE Workspace:**
  - **Left Panel:** Quick-start templates, style/theme selector, chat/refinement history, and prompt input with `Ctrl+Enter` / `Cmd+Enter` shortcut.
  - **Right Panel:** Sandboxed live preview (`iframe`) and raw HTML code viewer.
- **Quick Start Templates:** One-click presets for SaaS Landing Pages, Coffee Shops, Developer Portfolios, and Fitness Studios.
- **Style & Theme Presets:** Guide the visual aesthetic with options like *Modern Dark*, *Clean Light*, *Vibrant Startup*, and *Minimalist Serif*.
- **Responsive Viewport Switcher:** Preview your generated website in **Desktop (100%)**, **Tablet (768px)**, and **Mobile (375px)** sizes.
- **IDE Dark/Light Mode:** Toggle the builder interface between dark and light themes.
- **Export Options:** Copy the generated HTML directly to your clipboard or download it as `promptcraft-website.html`.
- **Zero-Build Architecture:** Everything lives inside a single `index.html` file—no bundler, framework, or local server required.

---

## Tech Stack

- **HTML5 / CSS3 / Vanilla JavaScript (ES6+)**
- **[Tailwind CSS](https://tailwindcss.com/) (CDN):** Utility-first styling for both the builder IDE and the generated websites.
- **[Lucide Icons](https://lucide.dev/) (CDN):** Clean, lightweight icon set.
- **[Google Fonts](https://fonts.google.com/):** `Inter` for UI typography and `JetBrains Mono` for the code viewer.
- **[Gemini API](https://ai.google.dev/):** Powers HTML generation and iterative code refinement.

---

## Getting Started

### 1. Run Locally
Because PromptCraft is a single-file application, no build step or package installation is required:

1. Download or clone this repository.
2. Open `index.html` directly in any modern web browser (Chrome, Edge, Firefox, Safari).

### 2. Configure Your Gemini API Key
When running outside of a managed environment that injects the key automatically, open `index.html` in your editor and add your Gemini API key to the `apiKey` variable inside the `<script>` tag:

```javascript
const apiKey = "YOUR_GEMINI_API_KEY";
```

> **Note:** For production deployments, avoid exposing your API key in client-side code. Route requests through a lightweight backend proxy or serverless function instead.

---

## How to Use

1. **Explore the Default Template:** PromptCraft loads a pre-built UI/UX Designer portfolio (`Maya Lin Design`) so you can immediately test the live preview and viewport toggles.
2. **Choose a Style:** Pick a visual theme from the **Style / Theme** dropdown.
3. **Enter a Prompt:** Either click a **Quick Start Template** chip or type your own description in the prompt box.
4. **Generate:** Click **Generate Website** (or press `Ctrl+Enter` / `Cmd+Enter`).
5. **Refine & Inspect:**
   - Send follow-up prompts to adjust colors, copy, or sections.
   - Use the **Desktop / Tablet / Mobile** icons in the top toolbar to check responsiveness.
   - Switch to the **Code** tab to view the generated HTML.
6. **Export:** Click **Copy Code** or **Download HTML** to save your site.

---

## Project Structure

```text
.
├── index.html   # Complete single-file application (UI, logic, default template, API integration)
└── README.md    # Project documentation
```

---

## License

This project is open source and available for personal and educational use.

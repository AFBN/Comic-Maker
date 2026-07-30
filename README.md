# Comic-Maker

A standalone, single-file web application designed to generate 1-page comic book layouts and graphic novel panels using AI. It features a guided, multi-step prompt builder, local history tracking, and specialized CSS to operate as a full-screen Single Page Application (SPA) even when embedded within Content Management Systems like WordPress.

# Custom Comic Creator

A standalone, single-file web application designed to generate 1-page comic book layouts and graphic novel panels using AI. It features a guided, multi-step prompt builder, local history tracking, and specialized CSS to operate as a full-screen Single Page Application (SPA) even when embedded within Content Management Systems like WordPress.

## Features

* **Step-by-Step Prompt Wizard:** A 4-step modal interface that guides users through constructing a comprehensive AI prompt by breaking it down into:
  * Art Style (e.g., 90s Superhero, Dark Noir, Japanese Manga)
  * Main Characters
  * Setting/Environment
  * Action/Plot
* **AI Image Generation:** Integrates directly with the [Pollinations.ai](https://pollinations.ai/) image generation API to render highly detailed comic pages on the fly based on user input.
* **Local History & Gallery:** Automatically saves the user's last 10 generated comics (including image URLs and prompt metadata) to the browser's `localStorage`, displaying them in a scrollable gallery.
* **"Nuclear" CMS Overrides:** Includes aggressive CSS rules designed to completely hide standard WordPress theme elements (headers, footers, sidebars, navigation) to force a distraction-free, full-bleed application environment.
* **Robust Asset Loading:** Utilizes a hidden DOM "staging area" to preload images. This allows the application to enforce strict timeouts (40 seconds) and handle API server rejections gracefully without breaking the UI.
* **Referrer Policy Bypass:** Injects `referrerpolicy="no-referrer"` into image requests to prevent 400/403 errors from strict servers that block third-party image embedding.

## Usage & Installation

This application requires no build tools or external libraries. 

1. **Deployment:** Copy the entire code block and embed it directly into an HTML file or a Custom HTML block within a page builder (like WordPress, Webflow, or Shopify).
2. **Initialization:** The "Nuclear WordPress Overrides" at the top of the `<style>` tag will immediately hide the surrounding website's layout. Click **Start New Comic** to open the wizard.
3. **Download:** Generated comics appear in the gallery below the header. Users can click the provided link to open the high-resolution image in a new tab to save it.

## Technical Architecture

* **Frontend:** Vanilla HTML5, CSS3, and JavaScript (ES6). No frameworks (React/Vue) are used.
* **State Management:** Uses browser `localStorage` to persist the `myComicHistory` array between sessions.
* **API Integration:** Constructs dynamic GET requests to `https://image.pollinations.ai/prompt/` using URI-encoded prompt strings and randomized seed integers to bypass caching and ensure unique generations.
* **Responsive Design:** Utilizes viewport units (`vw`, `vh`) and mobile-friendly modal sizing (`max-width: 600px`, `width: 90%`) to ensure compatibility across desktop and mobile devices.
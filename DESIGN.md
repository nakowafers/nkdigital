# DESIGN.md: Nicola's Retro Portfolio

## 1. Project Overview
A single-page, responsive personal portfolio website for Nicola Kahale. The site is designed to highlight professional capabilities as an AI Consultant, Solutions Engineer, and Graphic Designer. 

**Core Aesthetic:** The UI strictly emulates the original Nintendo Game Boy (DMG-01) and Pokémon Red/Blue. It relies on a monochromatic green color scheme, pixelated typography, and blocky, grid-based layouts. 

## 2. Visual Identity & Theming

### 2.1 Color Palette
The site must exclusively use the classic 4-color Game Boy palette. No modern shadows, gradients, or anti-aliasing should be used to blend these colors.

* **Color 1 (Background / Lightest):** `#9bbc0f` 
* **Color 2 (Highlight / Light):** `#8bac0f`
* **Color 3 (Shadow / Dark):** `#306230`
* **Color 4 (Text & Borders / Darkest):** `#0f380f`

### 2.2 Typography
* **Primary Font:** `'Press Start 2P', cursive` (via Google Fonts) or a similar web-safe 8-bit pixel font.
* **Styling:** All text should render in Color 4 (`#0f380f`). Line heights should be generous to simulate retro game dialogue readability. Font sizing should be responsive but always jump in whole, blocky increments to maintain the pixel art illusion.

## 3. Core UI Components

### 3.1 The "Dialogue Box" (Main Container)
All main content sections, headers, and cards must be styled as classic RPG dialogue boxes.
* **Background:** Color 1 (`#9bbc0f`)
* **Border:** Solid, thick (e.g., 4px - 6px), Color 4 (`#0f380f`)
* **Corners:** Square (0px border-radius).
* **Padding:** Heavy internal padding to keep text away from the thick borders.

### 3.2 The "Battle Menu" (Navigation & Lists)
Lists of skills or services should be formatted like the 4-move Pokémon battle menu.
* **Layout:** 2x2 Grid or a vertical list with a blinking selector.
* **Selector:** An 8-bit style right-facing triangle (`▶`) should appear next to list items on hover or to indicate the active section.

### 3.3 Buttons & Interactive Elements
* **Default State:** Styled like mini dialogue boxes. Text is uppercase.
* **Hover/Active State:** Invert the colors (Background becomes Color 4, Text becomes Color 1) to simulate a retro UI selection.

### 3.4 Animations
* **Dialogue Arrow:** A blinking downward arrow (`▼`) at the bottom right of the hero section, flashing on a 1-second interval to prompt scrolling.
* **Typing Effect (Optional):** Hero text loads in sequentially, mimicking a character speaking in-game.

## 4. Technical Architecture (Stitch Guidelines)

* **Framework:** React
* **Styling:** Tailwind CSS. (Map the custom hex codes to Tailwind configuration variables like `bg-gb-lightest`, `text-gb-darkest`, etc.).
* **Responsiveness:** The layout must stack vertically on mobile screens while retaining the thick borders and blocky padding. The dialogue boxes should simply stretch to 90-95% of the viewport width.
* **Assets:** Avoid external images where possible. Rely on CSS borders, flexbox/grid layouts, and text-based ASCII characters (`▶`, `▼`) to build the UI components.

## 5. Content Layout Structure

1.  **Hero (Encounter Screen):** "A wild NICOLA appeared!" Subtitle indicating roles (AI Consultant, Solutions Engineer).
2.  **About (Pokedex Entry):** Brief professional biography and transition narrative.
3.  **Skills (Moveset):** 4-grid layout highlighting: AI Integration, Web Apps, Graphic Design, and Solutions.
4.  **Contact (Item Bag):** Retro-styled call to action (e.g., "What will you do? -> [ MESSAGE ]").

# 🌐 Duplicate & Translate

A Figma plugin that instantly duplicates selected layouts and translates the text content (current support only Chinese -><- English) while preserving complex typography, auto-layout density, and list styles.

## 💡 The Problem

Designing multi-language interfaces often involves tedious manual translation and copy-pasting to test how text expansion or contraction breaks UI layouts. Existing translation plugins often strip out mixed font weights, destroy bulleted lists, or overwrite the original design.


## ✨ Features

- **Non-Destructive:** Always creates a duplicate of your selected frame or layer, leaving your original design untouched for easy side-by-side comparison.
- **Deep Translation:** Recursively searches through nested frames and auto-layouts to find and translate every text node.
- **Style Preservation:** maintains mixed text styles (e.g., a single text box with both bold and regular fonts, but you may need to contain the styled text in a separate text node) and list formatting.
- **Rapid UI Testing:** Allows designers to instantly stress-test button widths, card heights, and auto-layout rules against different languages.


## 🚀 Installation

**Install via Figma Community**: *[Link to Figma Community - Coming Soon]*



## 🛠️ Usage

- Select the Frame, Component, or Text Node you want to translate.
- Run **Duplicate & Translate** from your plugins list.
- A duplicate of your selection will instantly appear next to the original, populated with the translated text. *(Note: Current default configuration translates from Chinese to English).*


## 📄 License

MIT License


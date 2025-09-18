# Copilot Instructions for Currency Converter Project

## Project Overview
- **Single-file HTML/JS/CSS app**: The project consists of a single file, `Convert.html`, which implements a modern, responsive currency converter web app.
- **No build system**: There are no build steps, package managers, or external dependencies beyond CDN links (Bootstrap CSS, ExchangeRate-API).
- **No backend/server code**: All logic is client-side JavaScript embedded in the HTML file.

## Key Patterns & Conventions
- **UI/UX**: Uses Bootstrap 5 via CDN for styling. Custom CSS is included in a `<style>` block for layout and animation.
- **Currency Data**: Supported currencies are hardcoded as `<option>` elements in two `<select>` dropdowns.
- **API Integration**: Fetches live exchange rates from `https://api.exchangerate-api.com/v4/latest/{FROM}` using `fetch` in JavaScript.
- **Form Handling**: Currency conversion is triggered on form submit and also auto-triggered on input changes (debounced).
- **Error Handling**: User-facing errors are displayed in a dedicated error message div. API/network errors are caught and shown.
- **Swap Functionality**: A button swaps the source and target currencies in the dropdowns.
- **Result Display**: Conversion results and rates are shown in a styled result section.

## Developer Workflow
- **Edit and test**: Open `Convert.html` in a browser. No build or test commands are required.
- **Debugging**: Use browser DevTools (Console, Network tab) for debugging JavaScript and inspecting API calls.
- **Extending**: To add currencies, update the `<option>` lists in both dropdowns. To change the API, update the fetch URL and response handling logic.

## Examples
- **API call**: `fetch('https://api.exchangerate-api.com/v4/latest/USD')` returns a JSON object with rates.
- **Auto-convert**: Changing the amount or currency triggers conversion after 500ms debounce.
- **Error display**: If the API fails, the error message is shown and the result section updates accordingly.

## File Reference
- `Convert.html`: The only file. Contains all HTML, CSS, and JavaScript for the app.

## Special Notes
- **No external JS libraries** (other than Bootstrap CSS via CDN).
- **No persistent state**: All state is in-memory and resets on page reload.
- **No authentication or user accounts**.

---
For major changes, update this file to keep future AI agents productive.

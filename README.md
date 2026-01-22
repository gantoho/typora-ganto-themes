# Ganto Theme for Typora

Ganto is a clean, modern, and performance-optimized theme for [Typora](https://typora.io/).

It comes in two flavors:
1. **Ganto Light**: Light mode, compact layout.
2. **Ganto Dark**: Dark mode, compact layout with neon cyan accents.

## Features

- **Modular Structure**: Organized CSS for better maintainability.
- **Performance Optimized**: Uses CSS containment and modern CSS features.
- **Compact Design**: Optimized for information density, suitable for developers and technical writers.
- **Dark Mode**: High contrast dark theme with One Dark inspired code highlighting.

## Installation

1. Open Typora.
2. Go to **File** -> **Preferences** (or `Ctrl + ,`).
3. Click on **Appearance**.
4. Click the **Open Theme Folder** button.
5. Copy the following files/folders from this repository into the opened theme folder:
   - `ganto-light.css`
   - `ganto-dark.css`
   - `ganto` folder
6. Restart Typora.
7. Select **Ganto Light** or **Ganto Dark** from the **Themes** menu.

## Customization

You can easily customize the themes by editing the variable files:
- `ganto/base-light.css` for Light Mode variables.
- `ganto/base-dark.css` for Dark Mode variables.

Example: Changing the primary color in Dark Mode.

```css
/* ganto/base-dark.css */
:root {
    --ganto-primary: #ff00ff; /* Change to magenta */
}
```

## Structure

- `ganto-light.css`: Light mode entry point.
- `ganto-dark.css`: Dark mode entry point.
- `ganto/base-light.css`: Light mode variables and layout.
- `ganto/base-dark.css`: Dark mode variables and compact layout.
- `ganto/ui.css`: Shared UI components (uses variables).
- `ganto/code-light.css`: Light mode code block styling.
- `ganto/code-dark.css`: Dark mode code block styling.

Enjoy writing with Ganto!

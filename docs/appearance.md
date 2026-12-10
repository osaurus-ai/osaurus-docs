---
title: Appearance
sidebar_label: Appearance
description: Choose or create an Osaurus theme, switch between light and dark, and adjust text size and readability.
---

# Appearance

Choose a theme for Osaurus, set it to follow your Mac or use light or dark mode, and adjust the text size for all windows.

## Choose a theme

Open **Settings → General → Appearance → Theme**, then click a theme card. You can also choose one from **View → Theme** in the Mac menu bar.

**Osaurus** is the default theme. **Graphite** is monochrome, **Nord** uses cooler colors, **Paper** is light only, and **Terminal** is dark only.

## Change light or dark

1. Click **Settings** (the gear at the bottom of the narrow strip on the left edge of the window).
2. Click **General**.
3. Under **Appearance**, choose:
   - **System**: follows your Mac. If your Mac switches to dark in the evening, so does Osaurus.
   - **Light**
   - **Dark**

The change applies to every Osaurus window straight away. If the control is locked, the active theme only supports one appearance. Choose a theme that supports both to switch modes.

A quicker way: in the menu bar at the top of the screen, choose **View → Appearance**.

## Make text bigger or smaller

In the same place, drag **Text Size**. It goes from 70% to 160%, and 100% is normal. Everything in Osaurus scales with it, including chats, Settings and workflows.

You can also use **View → Zoom In**, **Zoom Out**, or **Actual Size**. For larger reading text without changing the app-wide zoom, use **Reading Size** when editing a theme.

## Create or share a custom theme

1. On the **Themes** page, click **New Theme** or open a card's **⋯** menu and choose **Duplicate**. Built-in themes can't be edited directly.
2. Choose your accent, tone, light or dark support, contrast, corners, and transparency. Under **Readability**, you can change reading size, line spacing, interface and code fonts, outlines, and control size.
3. Changes preview across Osaurus as you edit. Save when you're happy with them, or choose **Cancel** to restore the previous appearance.

Use the page's **⋯** menu to **Import Theme…**, **Export Active Theme…**, or **Show Themes Folder**. A custom theme's card also has **Edit JSON…** for fine-grained changes. A **Low contrast** badge marks a theme that falls below the contrast targets. macOS **Increase Contrast** turns on high contrast for every theme.

## Upgrading from a Classic theme {/* #where-did-custom-themes-go */}

Classic custom themes are converted to the current library. Your active theme stays active, and the original files stay in place. See [Upgrading from Osaurus Classic](/upgrading#themes-are-now-light-or-dark).

---

## Under the hood

- **Settings:** theme, appearance, and text size are app-wide controls, not part of [declarative configuration](/configuration).
- **Files:** custom themes are JSON files in `~/.osaurus/themes/library/`. Osaurus reloads external edits when it regains focus. **Reset to Preferences** removes the manual overrides. See the [tagged theme format reference](https://github.com/osaurus-ai/osaurus/blob/1.0.20/docs/THEMES.md).

# Minimalism UI

Jump to “Morning train” in your travel journal and check whether the entry is still a draft. Minimalism UI keeps the note’s properties just below its outline, so you can do both without switching tabs.

![Layout comparison for By the sea. On the left, Properties is behind a tab. On the right, the outline, draft status and location are all visible beside the same note.](./public/sidebar.png)

*Illustration of two panels sharing a tab group (left) and the configured sidebar (right).*

[**Add to Obsidian**](https://community.obsidian.md/plugins/minimalism-ui) · Desktop 1.13.0+ · [简体中文](README.zh.md)

## Before you enable Minimalism UI

On first use, Minimalism UI closes extra tabs and splits in the main editor. **Single-page mode is on by default.** The left sidebar starts empty, so the folder tree disappears from it. Your notes and folders stay where they are.

To keep a copy of your layout, enable the **Workspaces** core plugin. Run **Manage workspace layouts** from the command palette, name your layout and save it.

## Put the outline and properties together

1. In **Settings → Core plugins**, enable **Outline** and **Properties view**. Open a note with headings, or create `By the sea` and type `## Morning train` on its own line.
2. Go to **Settings → Community plugins → Browse**. Search for `Minimalism UI`, install it and enable it.
3. Open **Settings → Minimalism UI → Left sidebar**. Switch from **Home** to **Default**. Click **Add panel** twice. Check that **Outline** comes first and **File properties** comes second.
4. Back in your note, add a text property called `Status` in the lower panel and enter `Draft`. Click a heading in the outline to jump to it. The status stays in view, and the value is saved in the note.

If the sidebar collapses, widen the window and expand it. Each layout fits up to four panels. Drag to reorder them. To browse folders again, enable the **Files** core plugin and add its panel.

## Follow links from a home note

In single-page mode, each link opens in place, so you can follow a trail of notes without piling up tabs.

Create `Index` and select it under **Settings → Minimalism UI → Interaction → Home note**. Setting or changing the home note closes other tabs in the main editor. Type `[[By the sea]]` in `Index`, follow the link, then click **Back** at the top to return to `Index`.

To see which notes connect to your journal, enable the **Graph view** core plugin and change the second panel in **Default** to **Local graph**.

![By the sea in Obsidian, with the outline above a local graph linking the journal entry to Index, Kamakura and other notes.](./public/by-the-sea.webp)

## Return to your usual layout

- **For tabs and splits**, turn off **Single-page mode** under **Interaction**. Your sidebar settings stay in place.
- **For your previous workspace**, disable Minimalism UI, then load your saved layout with **Manage workspace layouts**. Disabling the plugin won’t reopen closed tabs or restore the sidebar automatically. To bring back the left toolbar, turn on **Settings → Appearance → Show ribbon**.

[MIT License](LICENSE) · © 2025 tcyeee

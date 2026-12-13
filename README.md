# SwarmStyleOrganizer

**A visual style and preset manager for SwarmUI.**

![Version](https://img.shields.io/badge/version-0.2.10--alpha-orange)
![Status](https://img.shields.io/badge/status-experimental-orange)
![Built with](https://img.shields.io/badge/built%20with-ChatGPT-10a37f)
![License](https://img.shields.io/badge/license-AGPL--3.0-blue)

## Why this project?

SwarmStyleOrganizer was born from a simple idea: managing a growing collection of image-generation styles should be as enjoyable as generating images.

Inspired by the style organizer available for Stable Diffusion WebUI, this extension brings a visual, folder-based workflow to [SwarmUI](https://github.com/mcmonkeyprojects/SwarmUI), while working with its native preset system rather than requiring a separate preset library.

## Features

| Feature | Description |
| --- | --- |
| Visual gallery | Browse presets with thumbnails and favorites. |
| Folder organization | Create nested folders, move presets and reorganize folders with drag and drop. |
| Multi-selection | Select multiple presets using modifier keys or a selection rectangle, then move or delete them together. |
| Integrated editor | Edit positive and negative prompts without leaving the organizer. |
| Prompt workflow | Activate native presets or insert and replace prompt text directly. |
| Thumbnail generation | Generate a preview using your own models and configurable generation settings. |
| Thumbnail editing | Crop, zoom and revisit locally stored thumbnail history. |
| Import and export | Manage and back up your preset collection. |
| Native integration | Access the organizer from the generation interface or its dedicated tab, with the option to return to the native browser. |

## Installation

1. Download [v0.2.10 Alpha](https://github.com/Daltoro/SwarmStyleOrganizer/blob/main/SwarmStyleOrganizer-v0.2.10-alpha.zip).
2. Extract the archive.
3. Place the `SwarmStyleOrganizer` folder inside your SwarmUI installation's `src/Extensions/` directory.
4. Restart SwarmUI so the extension can be compiled and loaded.
5. Refresh your browser with **Ctrl + F5** if necessary.

The expected structure is:

```text
SwarmUI/
└── src/
    └── Extensions/
        └── SwarmStyleOrganizer/
            ├── SwarmStyleOrganizer.cs
            ├── SwarmStyleOrganizer.csproj
            ├── Assets/
            └── Tabs/
```

If you use Stability Matrix, locate the actual SwarmUI package installation before copying the extension.

## Built with ChatGPT & vibe coding

This project is an experiment in **vibe coding** and human–AI collaboration.

The idea, feature requests, interface decisions and practical feedback come from **Daltoro**. ChatGPT assists with implementation, debugging, documentation and iterative development.

Rather than hiding the use of AI, this project embraces it openly. Features are shaped through conversation, tested in a real image-generation workflow, and refined based on feedback. AI-generated code is not a guarantee of correctness or security, and community review is welcome.

## Development status

**Current version: v0.2.10 Alpha**

This is an early, unofficial community extension. It is not affiliated with the SwarmUI developers. Compatibility with every SwarmUI version is not guaranteed.

- Back up your presets before experimenting.
- Deletion is permanent; there is no recycle bin yet.
- Bulk operations may partially complete if a request fails.
- Thumbnail history and some folder preferences are stored locally in the browser.
- Some features still require broader runtime testing.

## Roadmap

- Bulk thumbnail generation
- Improved multi-selection and folder management
- Final prompt preview and active preset ordering
- Better import/export and duplicate handling
- Easier installation and updates

These are planned improvements, not promises of completed features.

## Feedback & contributions

Bug reports, suggestions and code reviews are welcome through [GitHub Issues](https://github.com/Daltoro/SwarmStyleOrganizer/issues). Please include your SwarmUI version, extension version and reproduction steps when reporting a problem.

## Credits & license

- **Daltoro** — project creator, direction and testing.
- **ChatGPT by OpenAI** — AI-assisted development.
- [SwarmUI](https://github.com/mcmonkeyprojects/SwarmUI) — the host application.
- [SD WebUI Style Organizer](https://github.com/KazeKaze93/sd-webui-style-organizer) — inspiration for the workflow.

The project is intended to be distributed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**. See the repository license for the applicable terms.

---

*Made for people who spend almost as much time organizing their styles as generating images.*

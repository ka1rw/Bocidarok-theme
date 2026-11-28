# Bocchi Theme for Mochy Music

**English** | [Tiếng Việt](README.vi.md)

A **Bocchi the Rock!** theme module for [Mochy Music](https://github.com/realidkroo/Mochy-Music), an open-source Android music player. Bocchi pink everywhere, plus a custom player with a slowly spinning album, stickers, a hair clip hugging the album's edge, frosted-glass controls and its own font.

> Fan-made. Not affiliated with Mochy, the creators of Bocchi the Rock!, or any studio. See [Copyright & credits](#copyright--credits).

![banner](images/banner-v2.webp)

## What's inside

| Part | Description |
|---|---|
| **Look** | pink accent, cover colours off, rounded covers, blur and progressive blur on |
| **Font** | applied to the whole app (`scope: app`) |
| **App background** | wallpaper + dark veil + grain layer (`appBackground`) |
| **"Bocchi" player** | round spinning album with a frame, stickers, a hair clip hugging the album edge, Mochy-style lyrics, a frosted panel for the seek bar and controls, and a lyrics/queue bar in the same tone |
| **Options** | accent colour: Bocchi pink / Nijika yellow / Ryo blue / Kita red, and a rounder-covers toggle |

## Install

**Option 1: from a zip file**
1. Download `bocchi-theme.mochyymodule.zip` from the [Releases](../../releases) page.
2. In Mochy: **Settings → Modules → Add a module → Add from a file**, pick the zip, tap **Add**.
3. Open the module's page and flip **Enable**.
4. If the player doesn't switch by itself, **hold the player** and pick the **Bocchi** style.

**Option 2: from GitHub**
In Mochy: **Settings → Modules → Add a module → From GitHub**, then paste this repo's link. Mochy picks the zip with `mochyymodule` in its name from the newest release, and later releases show up as an **update** button.

Requirements: Mochy runs on Android 8 and up. Frosted glass on Android 10–11 uses a lightweight fallback, and on Android 7–9 a plain tint is shown instead ([details](https://mochy.fun/wiki/)).

## Structure

```
bocchi-theme/
├── manifest.json            # the module: look, font, background, player, options
├── icon-v2.png              # square icon, 512x512
├── images/
│   ├── banner-v2.webp       # module page banner (2:1)
│   ├── bg-v2.webp           # wallpaper (1080 px wide)
│   ├── grain.png            # subtle noise, transparent
│   ├── ring.png             # frame over the spinning album, transparent
│   ├── sticker-main-v2.png  # large sticker, transparent PNG
│   └── sticker-clip-v2.png  # hair clip, transparent PNG
└── fonts/
    ├── Ice-Cream.otf
    └── Quicksand-Bold.ttf
```

Paths in the manifest are **case sensitive**. Mochy reads images (`.png .jpg .webp .gif`) and fonts (`.ttf .otf`).

## Customising

- **Swap images:** replace the files with the same format. Stickers and the ring need a **transparent PNG**; the wallpaper is a normal image.
- **Album spin speed:** `spinSpeed` on the `cover` block (0.1 to 4).
- **Move the hair clip:** `x`, `y`, `rotate` and `width` of `sticker-clip-v2.png`. The album's diameter is the `width`/`height` of the `cover` block (230).
- **Colours:** the main colour comes from the *Accent colour* option. The frosted-glass tint is `#4D2A1030` (the first two digits are opacity).

### Replaced an image but the app still shows the old one?
Mochy may keep unpacked images keyed by their path. To fix it:
1. Rename the image (for example `icon-v3.png`) and update that name in `manifest.json`.
2. Bump `version`.
3. Delete the module (swipe its row left) and add it again. If it still persists, clear the app's cache in Android settings.

### Keep the wallpaper light
Decoding a 3000+ px image eats RAM and makes weaker phones stutter. A wallpaper 1080 px wide is plenty.

### Font
The Ice Cream font in this build is missing most Vietnamese accented letters, so Vietnamese song titles will mix in another font. For clean Vietnamese, set `font.regular` to a font that supports it (for example Quicksand).

## Build & release

```bash
# package
zip -q -X -r bocchi-theme.mochyymodule.zip manifest.json icon-v2.png images fonts

# release
gh release create v1.1 bocchi-theme.mochyymodule.zip --title "Bocchi Theme 1.1"

# small fix, upload over the same release
gh release upload v1.1 bocchi-theme.mochyymodule.zip --clobber
```

- The zip's name must contain `mochyymodule`.
- Keep the `id` (`bocchi-theme`) the same in every version and bump `version` each time.
- Validate the JSON before zipping: `python3 -c "import json; json.load(open('manifest.json'))"`

## References

**Mochy wiki**
- [Wiki home](https://mochy.fun/wiki/)
- [Module types](https://mochy.fun/wiki/#modules-types)
- [How modules work](https://mochy.fun/wiki/#modules-how)
- [Your first module](https://mochy.fun/wiki/#modules-first)
- [File structure](https://mochy.fun/wiki/#modules-files)
- [manifest.json](https://mochy.fun/wiki/#modules-manifest)
- [Icon & banner](https://mochy.fun/wiki/#modules-art)
- [Settings](https://mochy.fun/wiki/#modules-settings)
- [Adding & updating](https://mochy.fun/wiki/#modules-install)
- [Publishing on GitHub](https://mochy.fun/wiki/#modules-github)

**App source code**
- [realidkroo/Mochy-Music](https://github.com/realidkroo/Mochy-Music) (GPL-3.0)

## Copyright & credits

- **Mochy Music** is by [realidkroo](https://github.com/realidkroo), licensed GPL-3.0. This module is only a theme package that uses the app's module feature and contains no Mochy code.
- **Bocchi the Rock!** is by Aki Hamaji, with the anime produced by CloverWorks. Characters, artwork and names belong to their respective owners.
- **Character artwork** (wallpaper, stickers, hair clip, icon, banner) is fan-collected and is **not owned by the module author** nor licensed here. For a public repo, consider shipping only self-drawn placeholder images and letting users add their own, or use only art you have the right to share. Remove anything at the owner's request.
- **Quicksand** is designed by Andrew Paglinawan under the SIL Open Font License 1.1, from [Google Fonts](https://github.com/google/fonts/tree/main/ofl/quicksand).
- **Ice Cream** (the main display font): check the font's license before redistributing it with the module.
- Everything else (manifest, self-drawn background, ring, grain) is by the module author. A license such as MIT would fit those parts.

This is a fan project for personal and educational use.

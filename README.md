# Next for PS Vita

A PS Vita theme with the PlayStation Portal look, for the Vita's own home screen and start screen. PS Vita theme by rodi.

![Next's home screen on the PS Vita](images/home.png)

Themes with a newer PlayStation look rarely match the PS Vita. They never look quite right, and they take away the Vita's own beauty. Next has the PlayStation Portal's modern look, but it builds on the Vita's own OS and enhances it. It looks as if Sony came back and updated the Vita, and it is still distinctly a Vita. Next pushes Sony's theme limits as far as they go. Every part is designed on purpose and thought through. Everything a theme can change is used, and everything the Vita fixes in place is designed around.

![Next's start screen on the PS Vita](images/start_screen.png)

- Home screen: ten pages of the Portal's home, in the Vita's blue instead of the Portal's violet. Each page has a light behind its bubbles. The Portal's tab header sits top left: Apps on pages 1 and 2, Library from page 3. Each page's floor ends in a soft lit edge, so the next page rises from behind it as you swipe.
- Start screen: the Portal's glow comes out from under the Vita's peel and runs along the top and right edges. PlayStation shapes scatter from the corner, and the clock stands on the Portal's floor.
- Icons: 17 of the Vita's apps, each its own Vita icon redrawn in flat white on the Portal's grey. PS Store and Welcome Park keep Sony's icons: the Vita doesn't let a theme change them.
- Notices: the notification corner is the Portal's quick menu, ringed in the Vita's own cyan.
- Page dots like the Portal's tabs, and the background picker's pictures as Portal tiles.
- Music: the PS5's first start-up music, then its home menu music, looping.

### Next Campaign

A second theme, Next Campaign, adds the PlayStation Portal launch campaign's light, rings and spiral to the pages. Everything else is Next's.

## Download and install

Get `next.zip` (and `nextcampaign.zip` for Next Campaign) from the [Releases](../../releases) page. Every homebrew firmware, 3.60 to 3.74, with Custom Themes Manager: tested on a PCH-1000 with 3.65 (Ensō).

1. Install [Custom Themes Manager](https://redsquirrel87.com/custom-themes-manager) by Red Squirrel. In HENkaku Settings, turn on "Enable Unsafe Homebrew", then restart the Vita. Custom Themes Manager needs this to add themes to the Vita's list.
2. Make the folder `ux0:customtheme/Next/` and copy the files from `next.zip` into it, with `theme.xml` straight inside (not in a subfolder).
3. Open Custom Themes Manager and install Next from your local themes.
4. Pick Next in Settings > Theme & Background > Theme.

Next Campaign installs the same way, from its own folder (`ux0:customtheme/NextCampaign/`).

To remove a theme, uninstall it in Custom Themes Manager.

To update to a new version, uninstall the theme in Custom Themes Manager, copy the new files over the old ones and install it again.

### Files

| File | What it is |
| --- | --- |
| `theme.xml` | The theme's settings: name, colours, and which picture goes where |
| `bg01.png` to `bg10.png` | The ten home pages |
| `bg01t.png` to `bg10t.png` | Their pictures in the background picker |
| `lock.png` | The start screen |
| `icon_*.png` | The app icons |
| `notice_new.png`, `notice_none.png` | The notification corner, with and without notices |
| `dot_cur.png`, `dot_base.png` | The page dots |
| `preview_page.png`, `preview_lock.png`, `package.png` | The pictures Settings shows for the theme |
| `bgm.at9` | The music |

## Legal notice

This is an unofficial, non-commercial project. It is not made, endorsed, sponsored or approved by Sony Interactive Entertainment, and is not affiliated with it in any way.

"PlayStation", "PS Vita", "PS5" and "PlayStation Portal" are trademarks of Sony Interactive Entertainment. All trademarks belong to their respective owners and are used only to describe what this theme works with and what it looks like.

The theme's music is the PS5's own, (c) Sony Interactive Entertainment. Every picture is drawn for this theme; the app icons are redrawn after the Vita's own.

The theme is free and must not be sold. It is provided "as is", without warranty of any kind; use it at your own risk.

If you are a rights holder and have a concern about this project, please open an issue or contact the author and it will be dealt with promptly, including removal if you ask.

## Credits and licences

- Next: rodi - Instagram `@rodingley`, Discord `rodingley`
- Music: the PS5's first start-up and home menu music, (c) Sony Interactive Entertainment, made into the Vita's song format with the ATRAC9 encoder from [ps5-theme](https://github.com/Blaze414/ps5-theme) by Blaze414 (GPL-3.0), which uses [LibAtrac9](https://github.com/Thealexbarney/LibAtrac9)'s tables by Alex Barney (MIT licence)

The theme's own pictures are (c) 2026 rodi, licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/): you may share the theme unchanged with credit, but you may not sell it or share changed versions.

# TizenPortal – No Site Hints

This is a customized TizenPortal module with two changes:

- The color-button hint bar is always hidden on target websites.
- The optional **Ani.pm TV Player Controls** userscript opens Ani.pm's embedded
  Settlar player directly and enables remote-friendly navigation.

## Enable the Ani.pm player fix

1. Launch this module through TizenBrew.
2. Highlight the Ani.pm card and hold OK to edit it.
3. Open **User Scripts**, then **Video**.
4. Enable **Ani.pm TV Player Controls** for this site.
5. Close the editor and open an Ani.pm episode.

The player opens as a top-level page so TizenPortal can reach its controls.
Directional buttons move between controls, OK activates the focused control,
Play/Pause toggles playback, and Back returns to the episode page.

After returning with Back, the episode page displays a focused **Open TV
Player** button instead of immediately reopening the player.

## Recovery

If Ani.pm changes its player or the script causes a problem, press Back. You
can long-press Blue for Safe Mode, then disable **Ani.pm TV Player Controls**
in the Ani.pm card editor.

The fix currently recognizes `anipm.pk`, `ani.pm`, `ani.nz`, and
`embed.settlar.io`.

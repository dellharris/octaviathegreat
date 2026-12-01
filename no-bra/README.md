# No Bra — DJ Pack Site

Pitch page for `octavia.iduhouse.com/no-bra`.

Built from the same blueprint as the No Interference DJ pack (`../dj-pack/`).
Shares the hero video, artist photo, and IDU House logo from that folder via relative paths.

## Files to drop in before deploy

| Path | What it is |
|---|---|
| `audio/Octavia the Great - No Bra (Clean).mp3` | Clean version for the in-page player |
| `audio/Octavia the Great - No Bra (Dirty).mp3` | Dirty version |
| `audio/Octavia the Great - No Bra (Intro Mix) (Clean).mp3` | Intro mix clean |
| `audio/Octavia the Great - No Bra (Intro Mix) (Dirty).mp3` | Intro mix dirty |
| `assets/no-bra-dj-pack.zip` | Full pack ZIP for the download button |

## Update before deploy

- **BPM and Key** — the vitals bar shows `—` for BPM and Key until you fill them in. Edit the two `vital-value` elements with id `vitalBpm` and `vitalKey` in `index.html`, and update `vitalKeyName` with the full key name (e.g. Ab Minor).
- **Hero video** — currently using `../dj-pack/assets/performance.mp4`. Swap in a No Bra specific performance clip if one exists by updating the `src` on the `<video class="hero-bg">` tag.
- **ZIP size** — the download card says `ZIP` for size. Update the `download-meta` span once the ZIP is built.

## Deploy

Add a `/no-bra/` directory at the same level as `/dj-pack/` on the `octavia.iduhouse.com` server root.

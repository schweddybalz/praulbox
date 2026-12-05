# PraulBox™

One front door for the party games. A tiny Caddy container serves the game picker at `/` and
forwards each game's path to that game's own container:

| Path | Game | Container port |
|---|---|---|
| `/` | PraulBox picker | (this container, **8099**) |
| `/bingo/` | Music Bingo | 8086 |
| `/pinpanic/` | Pin Panic | 8087 |
| `/jeopardy/` | Jeopardy! | 8095 |

The games still answer on their own ports too, so `http://192.168.1.252:8095/tv` keeps working.

## Files
- `Caddyfile`: routes, `/x` → `/x/` redirects, a "game offline" page when a container is down.
  Only Funnel (from localhost) is trusted to pass the real client IP on in `X-Forwarded-For`.
- `site/`: the picker page (`index.html`), `down.html`, icons. Edit and refresh, no restart needed.
- `docker-compose.yml`: `caddy:2.10-alpine` with **host networking**, so it can reach the games
  on `127.0.0.1` and Funnel's connection arrives from localhost.

## Install on the NAS
1. Copy this folder to `/volume1/docker/praulbox`.
2. Container Manager → **Project → Create**, name `praulbox`, path `/volume1/docker/praulbox`,
   use the existing `docker-compose.yml`. It pulls Caddy and starts.
3. On the LAN, open `http://192.168.1.252:8099/`. You should see the picker.

If 8099 is already taken on the NAS, change `PRAULBOX_PORT` in `docker-compose.yml` and rebuild.

Caddyfile changes: Container Manager → `praulbox` → **Restart** (it's mounted read-only; no Build needed).

## Adding a game
1. In `Caddyfile`, add `redir /newgame /newgame/ 308` and a `handle_path /newgame/* { reverse_proxy 127.0.0.1:<port> }` block.
2. In `site/index.html`, copy one `<section class="game">` card and point it at `newgame/`.
3. The game itself must use relative URLs (see how the three games do it: `BASE` from `location.pathname`).

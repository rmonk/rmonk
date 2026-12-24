# Who am I?
I work in Threat Intelligence but I'm mostly a data science junkie.  Hobbies are 3d printing, cooking, games (of all kinds), and plants.

# Useful tools
- [SSH Autoproxy](https://github.com/rmonk/ssh-autoproxy): Network-aware SSH ProxyJump and browser SOCKS5/PAC proxy daemon.
- [Hey Whisper](https://github.com/rmonk/hey-whisper): A Whisper GUI for Linux that lets you take markdown voice notes.
- [Antigravity AppImage](https://github.com/rmonk/antigravity-appimage): Automated AppImage packaging and update pipeline for Google Antigravity 2.
- [Birdbuddy Downloader](https://github.com/rmonk/birdbuddy-downloader): Downloads Birdbuddy linked feeder images and videos.
- [Klipper Notifier](https://github.com/rmonk/klipper-notifier): Uses Notify! to present a live activity monitor of your klipper/moonraker setup while printing.
- [HubitatSyslogDriver](https://github.com/rmonk/hubitatSyslogDriver): Hubitat device driver to send logs to an external syslog server.
- [Romm Retroarch Sync](https://github.com/rmonk/romm-retroarch-sync): Desktop app for syncing game library between RomM and RetroArch.
- [AVML](https://github.com/rmonk/avml): Fork of MS's AVML Linux memory image tool with ability to stream the image over an SSH session.
- [Site-Monitor](https://github.com/rmonk/site-monitor): Simple container based site monitoring and alerting tool.
- [Claude Container](https://github.com/rmonk/claude-container): Claude Code on bento: browser terminal behind passkey login, egress proxy, commit signing.
- [Umami Importer](https://github.com/rmonk/umami-importer): Extracts recipes from URLs/PDFs and publishes clean pages for reliable import into umami.recipes.
- [Umami Recipe Relay](https://github.com/rmonk/umami-recipe-relay): Publishes cleaned-up recipe pages for one-click import into umami.recipes.
- [Bambuddy DragonBreath](https://github.com/rmonk/bambuddy-dragonbreath): Drive a DragonBreath (Panda Breath) chamber heater from Bambuddy print events, by the filament Bambuddy knows is in use.
- [AutoBackrest](https://github.com/rmonk/autobackrest): Auto-create Backrest backup plans for podman/docker compose (Arcane) project volumes.
- [Nginx FancyIndex](https://github.com/rmonk/nginx-fancyindex): Rebuild of alpine with the latest nginx and fancyindex.
- [3D Prints](https://github.com/rmonk/3d-prints): Parametric OpenSCAD models: suction cup window mounts, bird feeders, phone holder and more.

## Hardened images
I have a number of *-hardened repos here.  These are automatically rebuilt container images for several common projects which are behind on their security updates, mostly when it comes to dependencies.  With the massive uptick in CVEs over the past few months (as of Dec 2026), the biggest flaw in containerized workloads is coming to fruition.

Since I don't have the money for Aikido's auto-patching toolkit, I have claude rebuild from upstream with updated container images with as many patched versions as I can.  These rebuilds usually run weekly.

- [atuin-hardened](https://github.com/rmonk/atuin-hardened) ([ghcr.io/rmonk/atuin](https://ghcr.io/rmonk/atuin)): atuin sync server built from source on Debian 13, non-root, Trivy-gated.
- [backrest-hardened](https://github.com/rmonk/backrest-hardened) ([ghcr.io/rmonk/backrest](https://ghcr.io/rmonk/backrest)): Security-hardened from-source rebuild of backrest release images (Go toolchain, restic, Alpine), Trivy-gated.
- [ghost-hardened](https://github.com/rmonk/ghost-hardened) ([ghcr.io/rmonk/ghost](https://ghcr.io/rmonk/ghost)): Official Ghost image minus gosu/npm/yarn/pnpm store, current Debian, non-root, Trivy-gated.
- [grimmory-hardened](https://github.com/rmonk/grimmory-hardened) ([ghcr.io/rmonk/grimmory](https://ghcr.io/rmonk/grimmory)): Security-hardened rebuild of grimmory release images (kepubify, Java deps, Alpine), Trivy-gated.
- [jellyfin-hardened](https://github.com/rmonk/jellyfin-hardened) ([ghcr.io/rmonk/jellyfin](https://ghcr.io/rmonk/jellyfin)): Official Jellyfin image with current Debian and the server rebuilt with the current .NET runtime; weekly Trivy-gated builds.
- [openhop-hardened](https://github.com/rmonk/openhop-hardened) ([ghcr.io/rmonk/openhop-repeater](https://ghcr.io/rmonk/openhop-repeater)): Security-hardened multi-stage, multi-arch rebuild of openhop_repeater release images, Trivy-gated.
- [paperless-hardened](https://github.com/rmonk/paperless-hardened) ([ghcr.io/rmonk/paperless-ngx](https://ghcr.io/rmonk/paperless-ngx)): Upstream paperless-ngx image with current Debian and patched Python packages, no pip/gosu, uid 8000, Trivy-gated.
- [photoview-hardened](https://github.com/rmonk/photoview-hardened) ([ghcr.io/rmonk/photoview](https://ghcr.io/rmonk/photoview)): Photoview built from source with current Go, slimmer runtime, non-root, Trivy-gated.
- [pufferpanel-hardened](https://github.com/rmonk/pufferpanel-hardened) ([ghcr.io/rmonk/pufferpanel](https://ghcr.io/rmonk/pufferpanel)): PufferPanel built from source on Debian 13, non-root, Trivy-gated.
- [romm-hardened](https://github.com/rmonk/romm-hardened) ([ghcr.io/rmonk/romm](https://ghcr.io/rmonk/romm)): Hardened rebuild of upstream romm's image: security updates on top, Trivy-gated, smoke-tested.
- [syncthing-hardened](https://github.com/rmonk/syncthing-hardened) ([ghcr.io/rmonk/syncthing](https://ghcr.io/rmonk/syncthing)): Syncthing built from source with current Go/Alpine, Trivy-gated.

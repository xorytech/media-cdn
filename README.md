# media-cdn

Public media files for client websites, served through jsDelivr.

URL pattern (pin to a tag so files never change under a live site):

    https://cdn.jsdelivr.net/gh/xorytech/media-cdn@<tag>/<path>

| File | Site | Use |
|---|---|---|
| `brvl/rumcask-banner.mp4` | becauserumisavegetable.com | Homepage banner background video (1920x1080, 12 s loop, no audio) |
| `brvl/rumcask-banner.jpg` | becauserumisavegetable.com | Poster / fallback image for the banner video |

Keep files under 20 MB (jsDelivr limit for GitHub files). To replace a file, commit it and create a new tag, then update the site to the new tag.

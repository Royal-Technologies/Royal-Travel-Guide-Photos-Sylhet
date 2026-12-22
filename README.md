# Royal-Travel-Guide-Photos-Sylhet

Photos of places and hotels in the Sylhet division, part of the
[Royal Travel Guide Photos](https://github.com/Royal-Technologies/Royal-Travel-Guide-Photos)
asset library maintained by Royal Technologies for the Royal Travel
Guide plugin — reusable by any website, app, or service.

The main index repository holds the combined manifest and the full
documentation. This repository holds the photos for Sylhet division plus its
own `manifest.csv` / `manifest.json`.

## Structure

Photos are grouped by type, then district, then place/hotel slug:

```
hotels/moulvibazar/grand-sultan-tea-resort-golf-moulvibazar/01-1200.webp
hotels/moulvibazar/grand-sultan-tea-resort-golf-moulvibazar/01-600.webp
hotels/hotels/moulvibazar/grand-sultan-tea-resort-golf-moulvibazar/01-1200.webp
hotels/hotels/moulvibazar/grand-sultan-tea-resort-golf-moulvibazar/01-600.webp
manifest.csv
manifest.json
```

- **Large** (`-1200.webp`): longest side at most 1200px, WebP.
  Larger originals are shrunk keeping aspect ratio; smaller ones
  are never upscaled.
- **Thumbnail** (`-600.webp`): longest side at most 600px, WebP.
- Up to 6 photos per place/hotel, numbered `01`–`06`.
- A changed photo gets a new hash and a new file — never overwritten.
- Every photo records its source and license in the manifest.

## Usage

```
https://cdn.jsdelivr.net/gh/Royal-Technologies/Royal-Travel-Guide-Photos-Sylhet@main/hotels/moulvibazar/grand-sultan-tea-resort-golf-moulvibazar/01-1200.webp
```

Store only the repository name and relative path in your database,
and build URLs from one base-URL setting, so the CDN or domain can
change later without updating stored URLs.

## Photo credits

Many photos in this library come from
[Wikimedia Commons](https://commons.wikimedia.org) under Creative
Commons or public-domain licenses. The author, license and source
page for every such photo are recorded per photo in the manifest
(`credit`, `license` and `credit_url` fields in `manifest.json` /
`manifest.csv`).

If you reuse a photo, keep its attribution: credit the author named
in the manifest, link to the source page (`credit_url`), and follow
the terms of its license. Example credit line:

> Photo by <author>, via Wikimedia Commons, CC BY-SA 4.0

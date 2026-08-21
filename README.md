# Wayfair demo assets

Product images prepared for a chat-bubble UI demo. Rugs, sourced from Wayfair's
public product CDN and re-encoded with rounded corners.

## Contents

| Directory | Size | Corner radius | Notes |
| --- | --- | --- | --- |
| `rounded-238/` | 238x238 | 16px | 1x, sized to fit a mobile chat bubble |
| `rounded-476/` | 476x476 | 32px | 2x retina master |

All files are 8-bit RGBA PNG. The alpha channel is what produces the rounded
corners, so do not re-encode these as JPEG: the corners would fill in as solid
black. PNG or WebP only.

## Usage

Reference directly over HTTPS:

```
https://raw.githubusercontent.com/nitin364/wayfair-demo-assets/main/rounded-238/ashal-abstract-rug.png
```

Or through jsDelivr for CDN caching:

```
https://cdn.jsdelivr.net/gh/nitin364/wayfair-demo-assets@main/rounded-238/ashal-abstract-rug.png
```

## Provenance

Downscaled in one step from 1200x1200 masters on `assets.wfcdn.com`. Product
imagery remains the property of Wayfair and its suppliers; this repository exists
only to host sized copies for a UI demo.

# YouTube 2x

A Chrome extension that automatically sets the playback rate to 2x on YouTube.

## Installation

1. Open Chrome and navigate to `chrome://extensions`
2. Enable **Developer mode** using the toggle in the top-right corner
3. Click **Load unpacked**
4. Select the `youtube-2x` directory containing `manifest.json` and `content.js`

The extension is now active. Every YouTube page you visit will have its video speed set to 2x automatically.

## Icon

The extension icon (`icon16.png`, `icon48.png`, `icon128.png`) was generated with ImageMagick. To regenerate:

```bash
magick -size 128x128 xc:"#FF0000" -fill white -font Helvetica-Bold -pointsize 52 -gravity center -annotate 0 "2x" icon128.png
magick icon128.png -resize 48x48 icon48.png
magick icon128.png -resize 16x16 icon16.png
```

## Updating

If you edit the source files, go back to `chrome://extensions` and click the refresh icon on the extension card to reload it.

## Removal

To uninstall, go to `chrome://extensions`, find **YouTube 2x**, and click **Remove**.

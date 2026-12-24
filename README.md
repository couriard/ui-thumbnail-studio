# UI Thumbnail Studio

Makes Chrome Web Store screenshots and promo tiles in the browser. Pick a size, a layout and a background, paste in your screenshots, and download the finished image.

**[Try it live](https://couriard.github.io/ui-thumbnail-studio/)**. There is nothing to install, and your images never leave your browser.

![UI Thumbnail Studio with two screenshots placed side by side](examples/studio.jpg)

## Why I Made It

The Chrome Web Store asks for images at exact sizes, and a design tool is a slow way to make four versions of the same picture. I'm a designer, so I put the layout decisions into the tool: every layout has its spacing and text positions set, so you choose rather than adjust.

I used it to make the store art for Chatterbox, my voice notes extension:

![Chatterbox marquee tile made with UI Thumbnail Studio](examples/chatterbox-marquee-tile.png)

## How It Works

1. **Template size.** 1280 x 800, 640 x 400, 440 x 280 (small promo tile) or 1400 x 560 (marquee tile).
2. **Layout.** Seven with one window and five with two.
3. **Background.** 20 gradients and 26 flat patterns, such as waves, blobs, dots and stripes.
4. **Screenshots.** Click a slot and paste, drag a file in, or browse for one. Choose the corner radius, and shadow on or off.
5. **Text.** Sized to fit its space. The colour is picked to suit the background, or set it yourself.
6. **Download.** PNG or JPG.

## Rules Built Into The Tool

- Screenshots are only ever scaled in proportion, never stretched.
- The download is always the exact size the store asks for, with no transparent pixels.
- Backgrounds are drawn the same way every time, so the download matches the preview.

## Running It Yourself

Download `index.html` and open it in Chrome. It is one file with no build step. The only thing it loads is the Raleway font from Google Fonts.

## Adding Your Own Presets

Everything is in `index.html`:

- **Gradients:** add to `GRADIENTS`.
- **Patterns:** add a painter to `PATTERNS`, then pair it with a palette in `VECTORS`.
- **Layouts:** add to `LAYOUTS`. The icon in the sidebar is drawn from the layout itself.

## Licence

MIT. See [LICENSE](LICENSE).

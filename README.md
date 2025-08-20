# Brand Guard for Influencers: Shopify theme section

Fake giveaways and scam DMs use creators' faces. Check regularly where yours is used.

## Decisions

**Use the provider's snippet unchanged.** The script tag and the attribution line stay exactly as supplied.

**Keep the referral code in one place.** A `faceseek-widget` section with settings for heading, referral code and which widget to show, plus a page template that uses it.

**Be upfront about limits.** Keep screenshots and links when you file a report.

**Small.** Shopify may block third-party scripts on checkout pages; keep this on a normal page.

## Using it

- Add `sections/faceseek-widget.liquid` and `templates/page.face-check.json` to your theme.
- Create a page and pick the `face-check` template.
- Set the referral code in the theme editor.

```bash
# theme editor: Pages, then the face-check template
```

## Snippet

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## Open questions

- App block version
- Locale strings
- Preset with intro copy

## Related

For a web-based option instead of running your own, take a look at https://faceecho.com.

A similar-looking face is not proof of identity. Notes on responsible use: [docs/NOTES.md](docs/NOTES.md).

MIT

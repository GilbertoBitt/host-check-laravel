# Real host, real home?

## Use it when

You run a site for holiday-rental guests and want a face search or detector right on the page: Fake hosts reuse profile photos. Run a check before paying outside the platform.

## Do not use it when

- you want to find out who a stranger is
- you will search with photos you have no right to use
- a wrong match could hurt someone and nobody will check it

## What is inside

A service provider registers two Blade directives, `@faceSearchWidget` and `@aiDetectorWidget`. The referral code comes from config (`FACESEEK_REF`).

## Quick start

- [ ] `composer require` this package (or add it as a path repository).
- [ ] Set `FACESEEK_REF` in `.env`.
- [ ] Use the directive in a Blade view.

```bash
# resources/views/example.blade.php shows both directives
```

## Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Also worth a look

Related Space on Hugging Face: https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/. Handy for checking your expectations before you build anything.

Face search can be misused. Use it on your own photos or with permission, and read the service's terms. See [docs/NOTES.md](docs/NOTES.md).

MIT licensed. A working starting point rather than a finished product.

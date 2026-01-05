# laravel-awareness-course

The fake profile in your inbox

Phishing often comes from a profile with a stolen face. Staff can check it.

This is the Laravel package version of that page. It shows the face search widget from FaceSeek, so visitors can try the check without leaving.

Related: FaceSeek's API resources page, https://www.faceseek.online/resources#api.

## Get it running

- `composer require` this package (or add it as a path repository).
- Set `FACESEEK_REF` in `.env`.
- Use the directive in a Blade view.

```bash
# resources/views/example.blade.php shows both directives
```

## The snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Notes

A service provider registers two Blade directives, `@faceSearchWidget` and `@aiDetectorWidget`. The referral code comes from config (`FACESEEK_REF`).

- Auto-discovery reads `composer.json`; run `composer dump-autoload` after adding the package.
- Remember to cache config after changing `FACESEEK_REF` in production.

Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

---
Work in progress; see the roadmap. MIT licensed.

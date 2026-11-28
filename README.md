# PONKO Extensions

Official community extension catalog for PONKO.

## Catalog format

The catalog is `index.min.json`, a JSON array. Each extension entry should include
the metadata expected by the PONKO legacy Mihon/Tachiyomi JSON parser, such as:

- `name`
- `pkg`
- `apk`
- `lang`
- `version`
- `code`
- `nsfw`
- `icon` (optional)

## Important

This starter repository contains no extension APKs yet. Only add APKs that you
have permission to distribute and that have been reviewed for safety and licensing.

## Publishing

1. Upload this folder to a GitHub repository named `ponko-extensions`.
2. Enable public access if you want PONKO to fetch it without authentication.
3. Use the raw catalog URL:

   `https://raw.githubusercontent.com/YOUR_GITHUB_USERNAME/ponko-extensions/main/index.min.json`

4. Paste that URL into PONKO's Add Extension Repository field.

Do not add made-up APK URLs. Add an entry only after the APK is actually hosted.

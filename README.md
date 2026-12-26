# Meshifact links

This static page makes shared artifact links clickable in chat apps, which often ignore `meshifact://`
addresses. It has no backend.

A shared link looks like `https://meshifact.github.io/links/#/b/<key>`, with the first 8 characters of
the artifact's key. Its button opens `meshifact://b/<key>/download` in the Meshifact app, which shows
what matches and who published it, and downloads what you choose. A link with the whole key, as older
versions share, downloads at once. It never launches anything. The page also says what Meshifact is and
where to get it, and names the commands for people without the app.

Part of a key is a search, not proof of which artifact was meant, so check the publisher. Short links
need Meshifact 0.3.3 or later. If you host your own copy of this page, update it.

Browsers never send the part after `#`, so the host does not see which artifact was opened. Whoever can
change this page could make it read the artifact, so protect write access. A link identifies an artifact
and grants no access.

## Hosting

Publish the `main` branch of this repository with GitHub Pages. Every network uses that page unless
told otherwise. To use your own, host `index.html` on any static host and run:

```bash
meshifact network link-base https://get.example.com
```

## License

The font inside the page is Archivo, under the
[SIL Open Font License](ARCHIVO-LICENSE.txt). Everything else is under the [MIT license](LICENSE).

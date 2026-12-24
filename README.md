# Meshifact links

This static page makes shared artifact links clickable in chat apps, which often ignore `meshifact://`
addresses. It has no backend.

A shared link looks like `https://meshifact.github.io/links/#/b/<build>`. Its button
opens `meshifact://b/<build>/download` in the Meshifact app, which shows the artifact and downloads it.
It never launches anything. The page also says what Meshifact is and where to get it, and names the
`meshifact pull` command for people without the app.

Browsers never send the part after `#`, so the host does not see which artifact was opened. Whoever can
change this page could make it read the artifact, so protect write access. A link identifies an artifact
and grants no access.

## Hosting

Do not publish this version before the first release of the Meshifact app. Its button opens the app,
and its download link has to lead to a release that includes it.

Publish the `main` branch of this repository with GitHub Pages. Every network uses that page unless
told otherwise. To use your own, host `index.html` on any static host and run:

```bash
meshifact network link-base https://get.example.com
```

## License

The font inside the page is Archivo, under the
[SIL Open Font License](ARCHIVO-LICENSE.txt). Everything else is under the [MIT license](LICENSE).

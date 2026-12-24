# Meshifact links

This static page makes shared build links clickable in chat apps, which often ignore `meshifact://`
addresses. It has no backend.

A shared link looks like `https://meshifact.github.io/links/#/b/<build>`. Its button
opens `meshifact://b/<build>/download`, which the Windows installer registers. Meshifact then starts
if needed, shows the build and downloads it. It never launches anything. Versions of Meshifact
before 0.2 refuse this address, so update the team before publishing this page. For people who run Meshifact without the installer, the
page also links to the standard port, `http://127.0.0.1:4310`.

Browsers never send the part after `#`, so the host does not see which build was opened. Whoever can
change this page could make it read the build, so protect write access. A link identifies a build
and grants no access.

## Hosting

Publish the `main` branch of this repository with GitHub Pages. Every network uses that page unless
told otherwise. To use your own, host `index.html` on any static host and run:

```bash
meshifact network link-base https://get.example.com
```

## License

The font inside the page is Archivo, under the [SIL Open Font License](ARCHIVO-LICENSE.txt). The rest is under

[MIT](LICENSE)

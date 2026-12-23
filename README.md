# Meshifact links

This is a static page that makes shared build links clickable in chat apps. It has no backend.

1. Host `index.html` on any static host, for example `https://get.example.com/`.
2. Tell the network to use it: `meshifact network link-base https://get.example.com`

Links then look like `https://get.example.com/#/b/<build>`. The part after `#` is never sent to the
host. The page's button opens the recipient's own node at `http://127.0.0.1:4310`, so recipients
need Meshifact running on the standard port. A link identifies a build and grants no access.

## License

[MIT](LICENSE)

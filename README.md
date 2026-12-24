# Uploader Page

> The home page and privacy policy for a private tool that copies its owner's videos to their Google Drive.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

```mermaid
flowchart LR
    V[Owner's video files] --> R[rclone] --> G[(Owner's Google Drive)]
    P[This page] -. home page and privacy policy .-> R
```

Google asks every app that connects to Drive to have a public home page and a privacy policy. This repository holds those two pages. The tool itself is not offered to the public.

| File | Purpose |
| --- | --- |
| `index.html` | Home page |
| `privacy.html` | Privacy policy |

## License

MIT. See [LICENSE](LICENSE).

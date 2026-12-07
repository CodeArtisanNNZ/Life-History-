# Life History architecture

The homepage links to standalone educational HTML pages. Each topic loads its own presentation and interactive scripts directly in the browser.

## Components

| Component | Source | Responsibility |
| --- | --- | --- |
| Scientific topics | `earth.html`, `fossils.html`, `humans.html`, `phylogenetic-tree.html` | Topic content and navigation. |
| Interactivity | `darwin-study.js`, `prehistoric-gallery.js`, `visual-archive.js` | Topic-specific interactive material. |
| Sourcing and language | `sources.html`, `bangla-copy.js` | References and Bangla copy. |

## Maintenance

Start the site using `start-local.bat` and follow the topic links. Check source references and Bangla text alongside changes to educational content.

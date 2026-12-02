@AGENTS.md

## Notes for Claude Code
- Run `node --test tests/*.test.js` after every change, and `node scripts/build-sources.js` after any change to `data/resources.js`.
- `index.html` has a Content-Security-Policy meta tag that allows only Google Fonts and GoatCounter. AGENTS.md already rules out new outside requests; if one is ever approved, update the CSP too.
- SEPTA really serves some pages from `https://wwww.septa.org/` (four w's). Don't "fix" those links.

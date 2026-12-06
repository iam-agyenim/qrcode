# Church socials link page

A one-screen page with links to a church's Facebook, Instagram, YouTube and
TikTok accounts, titled "Our Church Socials". Built with React and Vite and
published on GitHub Pages at <https://iam-agyenim.github.io/qrcode/>.

`TODO(you):` say who it is for and how it is used (the repo name suggests
people reach it by scanning a QR code). Add a screenshot.

## How it is built

- `src/App.jsx` holds the whole page: a `socials` list (name, URL, icon)
  rendered as buttons. Icons come from `react-icons`, except TikTok, which is
  drawn as an inline SVG.
- `vite.config.js` sets `base: '/qrcode/'` so asset paths work under the
  GitHub Pages sub-folder.
- The built files (`assets/index-*.js`, `assets/index-*.css`) are committed
  and the root `index.html` points at them, which is how the page is served
  without a build step on GitHub.

## Change the links

Edit the `socials` array in `src/App.jsx`, then:

```bash
npm install
npm run build
```

## Known problem

Because the root `index.html` was replaced by the built version, it no
longer loads `src/main.jsx`, so `npm run dev` serves the old build
instead of your source. Building into a separate folder (for example
`docs/`, or a `gh-pages` branch) would keep the source `index.html`
intact.

`TODO(you):` if you used AI coding assistants on this, add the line "Built with help from AI coding assistants."

# KAITO documentation site

This repository builds and publishes the KAITO documentation site at <https://kaito-project.github.io/kaito.sh/>. It holds the [Docusaurus](https://docusaurus.io/) tooling only.

The documentation content lives in [kaito-project/kaito](https://github.com/kaito-project/kaito) under `website/` (`docs/`, `versioned_docs/`, `versioned_sidebars/`, `versions.json`, `sidebars.js`, `static/`). Edit docs there, not here.

## How the site is built

The `deploy` workflow checks out the docs content from `kaito-project/kaito`, copies the files below into its `website/` directory, runs `yarn build`, and publishes the result to GitHub Pages:

- `package.json`, `yarn.lock`
- `docusaurus.config.js`, `babel.config.js`
- `src/`

It runs on every push to `main` here, hourly to pick up docs changes merged in `kaito-project/kaito`, and on manual dispatch. Pull requests are built but not published.

## Local preview

```bash
git clone https://github.com/kaito-project/kaito
git clone https://github.com/kaito-project/kaito.sh
cp -R kaito.sh/package.json kaito.sh/yarn.lock kaito.sh/docusaurus.config.js kaito.sh/babel.config.js kaito.sh/src kaito/website/
cd kaito/website
yarn install --frozen-lockfile
yarn start
```

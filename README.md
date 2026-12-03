# KAITO documentation site tooling

This repository holds the [Docusaurus](https://docusaurus.io/) tooling that builds the KAITO documentation site at <https://kaito-project.github.io/kaito/docs/>.

The documentation content lives in [kaito-project/kaito](https://github.com/kaito-project/kaito) under `website/` (`docs/`, `versioned_docs/`, `versioned_sidebars/`, `versions.json`, `sidebars.js`, `static/`). Edit docs there, not here.

## How the site is built

The `deploy-docs` workflow in `kaito-project/kaito` checks out this repository at a pinned commit, copies the files below into `website/`, and runs `yarn build`:

- `package.json`, `yarn.lock`
- `docusaurus.config.js`, `babel.config.js`
- `src/`

After merging a change here, update the pinned commit in the `kaito` workflows to roll it out.

## Local preview

```bash
git clone https://github.com/kaito-project/kaito
git clone https://github.com/kaito-project/kaito.sh
cp -R kaito.sh/package.json kaito.sh/yarn.lock kaito.sh/docusaurus.config.js kaito.sh/babel.config.js kaito.sh/src kaito/website/
cd kaito/website
yarn install --frozen-lockfile
yarn start
```

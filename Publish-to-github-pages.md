Currently you have to push it manually:

```bash
yarn build-prod
git add -A
git subtree push --prefix dist origin gh-pages
```
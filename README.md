# Website of UML Fact Label
The source of https://umlfactlabel.github.io/. It is made with Jekyll, and GitHub publishes it on every push to `main`.

- **Presentation page:** edit it here. It is `index.md`, and the menu and the title are in `_config.yml`.
- **`app` folder:** do not edit it. It is generated from the repository [factlabels/factlabel](https://github.com/factlabels/factlabel), and each publication replaces it.

To change the page:

```
git pull
git add -A
git commit -m "Describe the change"
git push
```
Edit it after `git pull`, which is needed because the publication of `app` also adds commits here.

To see it before publishing it: `bundle install` the first time, and `bundle exec jekyll serve`.

The theme is [Alembic](https://alembic.darn.es/), with its [license](LICENSE), as in the [website of FM Fact Label](https://github.com/fmfactlabel/fmfactlabel.github.io).

# quarto-opr-test

Test paper for [quarto-opr](https://github.com/mitchelloharawild/quarto-opr).

```sh
quarto preview index.qmd --port 8000
```

Then open the page with `?review=view` to read reviews or `?review=write`
to write one. `http://localhost:8000` is listed in `.github/peer-review.json`,
so sign-in works from the preview.

To pick up changes to the extension, copy `_extensions/opr/` from the
quarto-opr repository over the one here.

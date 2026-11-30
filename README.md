# Canon Learning Docs

The guides at [canonlearning.io/docs](https://canonlearning.io/docs/): how to
set up a computer for writing a [Canon Learning](https://canonlearning.io)
course, and how to make, change, and contribute to one.

Each page is a Markdown file in `src/`, and `src/SUMMARY.md` lists them in
order. The site is built with [mdBook](https://rust-lang.github.io/mdBook/).
`theme/canon.css` gives it the colors of a lesson page.

## Preview

With mdBook installed (`brew install mdbook`, or a download from its
releases page):

- `mdbook serve` previews the site at `http://localhost:3000` and reloads
  when a file is saved.
- `mdbook build` writes it to `book/`.

A push to `main` publishes the site with the GitHub Action in
`.github/workflows/publish.yml`.

## License

The guides are CC BY 4.0.

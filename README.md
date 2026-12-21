# Zakaria Aladem – Portfolio

Source of my robotics and mechatronics portfolio: **https://zakaria0aladem.github.io/portfolio/**

Built with Jekyll on the [Academic Pages](https://github.com/academicpages/academicpages.github.io) theme and published with GitHub Pages.

## Where things are

| Path | Contents |
|---|---|
| `_pages/about.md` | Home page |
| `_portfolio/` | One Markdown file per project. `order` sets its place on the Portfolio page, `header.teaser` its card image |
| `_data/navigation.yml` | Top menu links |
| `_config.yml` | Site title, sidebar profile and links |
| `images/` | Profile photo, favicons and project images |
| `files/` | Downloadable files (CV) |

## Run locally

```bash
bundle install
bundle exec jekyll serve -l -H localhost
```

Then open http://localhost:4000/portfolio/. Or with Docker: `docker compose up`.

## License

Theme code is MIT licensed (see `LICENSE`). Content and images are my own.

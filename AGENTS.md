# Repository Guidelines

## Project Structure

This repository hosts a Jekyll Now blog. Write articles in `_posts/` and edit standalone pages such as `about.md` and `404.md` at the root. The homepage in `index.html` lists post titles and excerpts.

- Use `_layouts/` for page and post templates and `_includes/` for shared HTML and Liquid snippets.
- Edit `style.scss` and its `_sass/` partials for styling. Store article images in `images/<dated-post-slug>/`.
- Keep site settings and plugins in `_config.yml`. Leave generated `_site/` output out of commits.

## Local Development

Install Ruby, Jekyll, and the configured plugins. The repository ignores local Gemfiles. Run these commands from the repository root.

- `gem install jekyll jekyll-feed jekyll-sitemap` installs the site generator and plugins.
- `jekyll build` renders the site into `_site/`.
- `jekyll serve` starts a preview at `http://localhost:4000/`. Restart it after changing `_config.yml`.

## Writing and Coding Style

Name new posts `YYYY-MM-DD-lowercase-slug.md`. Keep published slugs stable because the permalink pattern is `/:title/`. Match recent posts by including `layout: post`, a quoted title and description, a date with UTC offset, and tags in YAML front matter. Add `series` when applicable.

Use GitHub-flavored Markdown and fenced code blocks with language identifiers. Indent new HTML, Liquid, and SCSS by two spaces per level. Prefix internal template links with `{{ site.baseurl }}`. No formatter or linter is configured.

## Validation

There is no automated test suite or coverage threshold. Run `jekyll build` and inspect the preview before submitting. Check the homepage excerpt, article permalink, links, images, and code formatting. For shared layout or style changes, check both desktop and mobile widths.

## Commits and Pull Requests

Recent article commits use a lowercase `post:` prefix, as in `post: tighten letting-an-agent-borrow-a-key-on-windows`. Keep each commit focused. In pull requests, summarize the change, link related issues when applicable, and describe the checks performed. Include screenshots for visible layout changes.

# Nate's Blog

Source for [natedalo.blog](https://natedalo.blog), a [Jekyll](https://jekyllrb.com) site using the
minima theme. A GitHub Actions workflow builds it on every pull request and deploys `main`.

## Install

Install the Ruby version in `.ruby-version`, then:

```sh
bundle install
```

## Serve locally

```sh
bundle exec jekyll serve --drafts --livereload
```

Open <http://localhost:4000>. Drafts in `_drafts/` show up, and the page reloads when files change.
Restart the server after editing `_config.yml`.

## Write a post

```sh
bin/new-post "My post title"            # draft in _drafts/
bin/new-post --publish "My post title"  # dated post in _posts/
```

Text before the `<!--more-->` line is the excerpt shown on the home page. To publish a draft, move
it to `_posts/` and name it `YYYY-MM-DD-title.markdown`.

## Build

```sh
bundle exec jekyll build
```

The output goes to `_site/`, which is not committed.

## Deploy

Pushes to `main` deploy through `.github/workflows/pages.yml`. In the repository's Settings, Pages,
the source must be set to GitHub Actions. Dependabot opens monthly update pull requests for gems
and workflow actions.

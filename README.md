# Alex Molas

Minimal Jekyll site for my personal blog. Feel free to copy and edit it and use it on your own.

# Run the site locally

Use [mise](https://mise.jdx.dev/) to install the Ruby version pinned in `mise.toml`.
The Ruby bundled with macOS is too old for the site's dependencies.

```sh
mise trust
mise install
mise exec -- bundle install
mise exec -- bundle exec jekyll serve
```

Open http://localhost:4000. If mise is activated in your shell, you can also run
`bundle exec jekyll serve` directly.

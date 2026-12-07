# Personal blog

This site is built with [Hugo](https://gohugo.io/) and the [Blowfish theme](https://blowfish.page/).

## Local development

Install Hugo v0.170.1, then initialize the theme submodule when cloning:

```sh
git clone --recurse-submodules https://github.com/samus-aran/blog-resources.git
cd blog-resources
hugo server
```

If you already cloned the repository without submodules, run
`git submodule update --init themes/blowfish` first.

To build the production site:

```sh
hugo --minify
```

The Woodland palette, homepage frog pond and sparkles, and frog favicon live
outside the Blowfish submodule so theme upgrades stay independent.

## Publishing

GitHub Actions builds pull requests and publishes changes merged to `master`
to `samus-aran/samus-aran.github.io`. The workflow can also be run manually
from the Actions tab on `master`.

The `PAGES_DEPLOY_TOKEN` repository secret must be a fine-grained personal
access token with Contents read and write access to
`samus-aran/samus-aran.github.io`. The token owner must have write access to
that repository. Renew the secret when the token expires.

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

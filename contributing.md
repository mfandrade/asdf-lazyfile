# Contributing

Testing Locally:

```shell
asdf plugin test <plugin-name> <plugin-url> [--asdf-tool-version <version>] [--asdf-plugin-gitref <git-ref>] [test-command*]

asdf plugin test lazyfile https://github.com/mfandrade/asdf-lazyfile.git "lazyfile --version"
```

Tests are automatically run in GitHub Actions on push and PR.

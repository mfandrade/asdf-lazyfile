<div align="center">

# asdf-lazyfile [![Build](https://github.com/mfandrade/asdf-lazyfile/actions/workflows/build.yml/badge.svg)](https://github.com/mfandrade/asdf-lazyfile/actions/workflows/build.yml) [![Lint](https://github.com/mfandrade/asdf-lazyfile/actions/workflows/lint.yml/badge.svg)](https://github.com/mfandrade/asdf-lazyfile/actions/workflows/lint.yml)

[lazyfile](https://github.com/pixtur/lazyfile) plugin for the [asdf version manager](https://asdf-vm.com).

</div>

# Contents

- [Dependencies](#dependencies)
- [Install](#install)
- [Contributing](#contributing)
- [License](#license)

# Dependencies

- `bash`, `curl`, `tar` and/or `unzip`, and [POSIX utilities](https://pubs.opengroup.org/onlinepubs/9699919799/idx/utilities.html).
- `SOME_ENV_VAR`: set this environment variable in your shell config to load the correct version of tool x.

# Install

Plugin:

```shell
asdf plugin add lazyfile
# or
asdf plugin add lazyfile https://github.com/mfandrade/asdf-lazyfile.git
```

lazyfile:

```shell
# Show all installable versions
asdf list all lazyfile

# Install specific version
asdf install lazyfile latest

# Set a version globally (on your ~/.tool-versions file)
asdf set --home lazyfile latest

# Now lazyfile commands are available
lazyfile --version
```

Check [asdf](https://github.com/asdf-vm/asdf) readme for more instructions on how to
install & manage versions.

# Contributing

Contributions of any kind welcome! See the [contributing guide](contributing.md).

[Thanks goes to these contributors](https://github.com/mfandrade/asdf-lazyfile/graphs/contributors)!

# License

See [LICENSE](LICENSE) © [Marcelo F Andrade](https://github.com/mfandrade/)

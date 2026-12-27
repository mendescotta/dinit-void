# Copilot instructions

Read the README and packaging templates. Do not run privileged install/build operations on the host. Never use secrets or publishing credentials; do not publish packages.

For shell changes, run `make check`, as CI does; it needs shellcheck and dinit (for `dinit-check`). Do not run package installation or privileged build commands on the host.

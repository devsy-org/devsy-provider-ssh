# Devsy SSH Provider

> Development has moved to [devsy-org/providers](https://github.com/devsy-org/providers/tree/main/ssh). This repository only hosts releases. Open issues and pull requests there.

This repository hosts the default SSH provider configuration used in Devsy.

## Usage

To add this SSH provider from the CLI, use the `provider add` command along with your remote host to deploy to. For example:

```shell
devsy provider add ssh -o HOST=user@my-domain.com
```

Please note, the SSH host must be accessible via ssh user@my-domain.com with passwordless login and the user being either root or in the docker group.

## Compatibility

We only support Linux machine as remote hosts.

### Windows

There are known issues with the default windows SSH installation in some setups. If you're unable to connect to your host by default,
try to enable the `USE_BUILTIN_SSH` option
```shell
devsy provider add ssh --option USE_BUILTIN_SSH=true
# or if already installed
devsy provider set-options ssh --option USE_BUILTIN_SSH=true
```

This forces the provider to use the builtin SSH client over the one accessible in your shell.
You will need to add the identities file manually to your SSH config in case it's not the default key:
```ssh
Host my-domain.com
    User my-user
    IdentityFile ~/.my-dir/my-key
```

## Options

This provider has the following options:

| NAME            | REQUIRED | DESCRIPTION                                                | DEFAULT           |
|-----------------|----------|------------------------------------------------------------|-------------------|
| HOST            | true     | The SSH Host to connect to. Example: my-user@my-domain.com |                   |
| AGENT_PATH      | false    | The path where to inject the Devsy agent to.              | /tmp/devsy/agent  |
| DOCKER_PATH     | false    | The path of the docker binary.                             | docker            |
| EXTRA_FLAGS     | false    | Extra flags to pass to the SSH command.                    |                   |
| PORT            | false    | The SSH port to use.                                       | 22                |
| USE_BUILTIN_SSH | false    | Use the builtin SSH package.                               | false             |

## Logging

Provider diagnostics are written to stderr as JSON by default. Set `DEVSY_LOG_LEVEL` to `error`, `warn`, `info`, `debug`, or `trace`. The standalone default is `info`. When `DEVSY_LOG_LEVEL` is unset, `DEVSY_DEBUG=true` selects `debug`. Devsy supplies its effective level when it starts the provider.

Set `DEVSY_LOG_FORMAT` to `json`, `text`, `plain`, or `logfmt` to select a format. An unset value or `auto` selects JSON. At `trace` level, the external SSH client receives `-vv`. SSH command output and remote stderr remain on their established streams.

# Extra

For more detail, see the [Devsy Documentation](https://devsy.sh/docs/managing-providers/what-are-providers).

### Remote shell requirements

The SSH server must run Linux with `/bin/sh` and the standard base tools used by
Devsy (`uname`, `id`, `mkdir`, `test`, `cat`, `chmod`, and `mv`). Bash, Zsh, and Fish
are supported as the SSH account login shell. Bootstrap scripts execute through
`/bin/sh`; the login shell does not need to understand POSIX script syntax.
Login startup files must leave stdout clean because it carries the bootstrap
handshake and tunnel bytes. Send diagnostics to stderr.

The SSH login shell is independent of the shell inside the workspace container.
`DOCKER_PATH` selects one executable path, including paths containing spaces; it
is not a command line with flags. The provider sends the bootstrap as a command
argument and reserves stdin for protocol data. It does not require SCP.

# mtech

The MussiTech command line. Its one tool today is `artifacts`: it builds pages and publishes them at `artifacts.mussi.tech`.
The package installs two commands: `mtech` (each tool under it) and `mt-art`, the same as `mtech artifacts`.

**Access is by invitation.** Anyone can install the tool, but it does nothing on the server until the owner approves its sign-in. There is no sign-up.

This repository holds only the released package. The source is not public.

## Requirements

- macOS, Linux, or Windows through WSL
- Node.js 24 or newer, with npm

## Install

```
npm i -g https://github.com/mussitech/mtech/releases/latest/download/mtech.tgz
mtech --version
```

If npm answers `EEXIST`, an older `mt-art` package holds the command: run `npm rm -g mt-art`, then install again. Your session and projects stay.

If npm says it may not write to its global folder, do not use `sudo`: install Node with a version manager, or point npm at a folder of yours with
`npm config set prefix ~/.npm-global` and add `~/.npm-global/bin` to your PATH.

Sign this machine in with `mtech login`: you approve it in your browser and tick the projects it reaches. `mtech` shows where to start,
`mtech help --all` lists every command.

## Update

The same line as the install. It always brings the latest version:

```
npm i -g https://github.com/mussitech/mtech/releases/latest/download/mtech.tgz
```

If you use the agent skill, refresh it afterwards with `mtech skill install`.

For one version, use `https://github.com/mussitech/mtech/releases/download/vX.Y.Z/mtech.tgz`.

npm does not check a checksum: the line above trusts GitHub and the connection to it. Next to each file is its `.sha256`, to check one yourself
before installing (on macOS, `shasum -a 256 -c` in place of `sha256sum -c`):

```
curl -fLO https://github.com/mussitech/mtech/releases/latest/download/mtech.tgz
curl -fLO https://github.com/mussitech/mtech/releases/latest/download/mtech.tgz.sha256
sha256sum -c mtech.tgz.sha256 && npm i -g ./mtech.tgz
```

## Uninstall

```
mtech logout
npm rm -g @mussitech/mtech
```

Your projects stay in `~/.mussi-artifacts`; delete that folder yourself if you no longer need them.

## License

Copyright MussiTech. All rights reserved. The package is not open source (`UNLICENSED`): it may be installed and used only by people the owner
invited, and may not be copied, changed or redistributed. The third-party code inside it keeps its own licenses (`THIRD-PARTY-NOTICES.txt` in the package).

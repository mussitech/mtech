# mtech

The MussiTech command line: it builds pages and publishes them at `artifacts.mussi.tech`, from your terminal.

**Access is by invitation.** Anyone can install the tool, but it does nothing on the server until the owner approves its sign-in. There is no sign-up.
This repository holds only the released package. The source is not public.

## Start in 3 steps

You need [Node.js 24 or newer](#requirements) first.

**1. Install**

```
npm i -g https://github.com/mussitech/mtech/releases/latest/download/mtech.tgz
mtech --version
```

You see the version, for example `mtech 1.26.0 (…)`.

**2. Sign this machine in**

```
mtech login
```

Your browser opens (on WSL, your Windows browser). Sign in, tick the projects this machine may reach, confirm with your passkey. No browser on this machine? See [Signing in](#signing-in).

**3. Check it**

```
mtech whoami
```

```
Using: this machine's session, "my-laptop" (AbCdEfGhIjKlMnOpQrStUv)
Account: you@example.com
Ends: 2027-01-23 09:00Z unless used again
Reaches: acme
```

## Requirements

- macOS, Linux, or Windows through WSL. **Native Windows (PowerShell, cmd) is not supported yet.**
- Node.js 24 or newer, with npm. The simplest way to get it is [nvm](https://github.com/nvm-sh/nvm):

```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.42.0/install.sh | bash
```

Close the terminal, open a new one, then:

```
nvm install 24
```

`node -v` now shows `v24` or higher.

### macOS

Open Terminal, install Node with the lines above, then follow [Start in 3 steps](#start-in-3-steps).
If nvm says it found no profile file, run `touch ~/.zshrc` and its install line again.

### Linux

Ubuntu and Debian may need `curl` first:

```
sudo apt update && sudo apt install -y curl
```

Then install Node with the lines above and follow [Start in 3 steps](#start-in-3-steps).

### Windows (through WSL)

1. Open PowerShell **as administrator** and run:

   ```
   wsl --install
   ```

2. Restart the computer when it asks. Open **Ubuntu** from the Start menu and choose a user name and a password.
3. Inside Ubuntu, follow the [Linux](#linux) steps. Type every `mtech` command there, not in PowerShell.

Keep your files in the Linux home folder (`~`), not under `/mnt/c`: there they are slow, file permissions are lost and upper and lower case look the same.

## Signing in

You sign a machine in once. There is no password or token to copy.
The session stays while you use it at least once a month.

### With a browser on the same machine

```
mtech login
```

```
Asking accounts how to sign in...
Your browser was opened: sign in there and approve this terminal. If nothing opened or it cannot get back, press Ctrl-C and run: mtech login --no-browser
```

In the browser: sign in, tick the projects, approve with your passkey. Nothing is ticked for you.

The first time, if you use Claude Code or Antigravity, the terminal then asks `Teach your AI agent to use mtech? [Y/n]`. Enter means yes; a no is not asked again (`mtech skill install` does it any time).

On WSL this opens your Windows browser. After 10 seconds the terminal also shows an address and `code (hidden):`. Ignore it and finish in the browser.
If the browser cannot get back, press Ctrl-C and run `mtech login --no-browser`.

### Without a browser (SSH, a server)

```
mtech login --no-browser
```

Over SSH, plain `mtech login` does the same. Approve it at `accounts.mussi.tech/connect` ("Connect a machine" on your account page opens it). The terminal shows 8 letters:

```
Asking accounts how to sign in...
Open https://accounts.mussi.tech/connect on any device signed in with your passkey and type:

    WXYZ-QRST

Approve it there, then type here, within 5 minutes, the 8 digits it shows. The letters last 10 minutes. Never send the digits to anyone.
digits (hidden):
```

1. On your phone or computer, open `accounts.mussi.tech/connect` and type the letters.
2. Check the machine shown is yours, tick the projects (the page calls them publishing addresses) and press "Allow with passkey".
3. Type the 8 digits from that screen into the terminal and press Enter. Nothing shows while you type.

**A computer that signed in before (with `mtech` 1.28.0 or newer) types no digits:** step 2 is enough, and the terminal says `Approved: no digits needed.`
You type them the first time on a computer, and again when accounts no longer knows it (you ran `mtech logout` on it, or on your account page under Machines you pressed
"Disconnect", or "Forget" under "Connected before", or signed out everywhere), when it signs in from another country or after 180 days unused, and when you give it more than it had.

Your phone has no passkey yet? On a computer where you are signed in, open accounts.mussi.tech, go to Security, press "Add passkey", then "Continue", and choose your phone when
the browser asks.

### When it works

The first time on a machine it asks you to confirm the account. Answer `y` (or `s` in Portuguese):

```
Connected as you@example.com. Keep? [y/n] y
```

Then:

```
Connected as you@example.com
Logged in as "my-laptop" (AbCdEfGhIjKlMnOpQrStUv), until 2027-01-23 09:00Z if used at least monthly.
Reaches: acme
For every project on a machine: open accounts.mussi.tech on your phone or your own computer and, under "Artifacts", open "⋯" beside its name and press "Give everything" ("Liberar tudo").
Nothing syncs until chosen: mtech artifacts projects add <project>
```

If your system language is Portuguese, the sign-in speaks Portuguese.

### A machine limited to some projects (`--only`)

For a computer that must see one project and nothing else:

```
mtech login --only acme
```

Several: `--only acme,beta`. It always uses the 8 letters, even with a browser here, so the list of your other projects never appears on that machine.

- **The project must already exist.** Claim the address in your account, or create the project first, on a machine that is already signed in: `mtech artifacts init acme --client acme --lang en`, then `mtech artifacts push acme`.
- The limit stays with the machine: signing in again does not widen it. To widen it on purpose, run `mtech artifacts machines allow <machine id> <project>` on a machine with no limit, then `mtech whoami` on the limited one.
- **Remembered by mistake?** If that sign-in failed, run `mtech login --only` again with the right list. A machine that did sign in with a limit keeps it: only `machines allow` widens it.

### When something goes wrong

| You see | What to do |
| --- | --- |
| `Reaches: no project` | No project was ticked. On a machine with no limit, run the `mtech artifacts machines allow …` line it prints. No other machine? Open accounts.mussi.tech and, under "Artifacts", open "⋯" beside its name and press "Give everything": it gives this machine every project. |
| `no project was chosen on the consent screen` … `nothing was switched` | Run `mtech login` again and tick at least one project. |
| `no open invitation for the name …` | Your `mtech` is old. [Update](#update), then sign in again. |
| `The letters expired` | Run `mtech login` again. The letters last 10 minutes, the digits 5 minutes after you approve. |
| `Those are not the digits it shows` | Look at the screen again and retype them. |
| `This request ended` | Too many wrong tries, or time ran out. Run `mtech login` again. |
| The approval page says a name `which is not one of your publishing addresses` | Check the spelling, claim the address in your account, or create the project first. |
| The browser never comes back to the terminal | Press Ctrl-C, then `mtech login --no-browser`. |

A sign-in that fails leaves your session as it was. With `--only`, the limit is remembered even when that sign-in failed.

## Everyday commands

| Command | What it does |
| --- | --- |
| `mtech whoami` | Which account this machine uses and what it reaches |
| `mtech artifacts list` | Your links, newest first |
| `mtech artifacts publish page.html --client acme` | New page: prints its link |
| `mtech artifacts update acme/<hash> page.html` | New content at the same link |
| `mtech artifacts pull acme` | Bring a project's changes from your other machines |
| `mtech artifacts push acme` | Send this machine's changes |
| `mtech artifacts status` | What waits to be sent or taken; changes nothing |
| `mtech panel` | Open your account page: machines and passkeys |
| `mtech logout` | End this machine's session |
| `mtech update` | Bring `mtech` itself to the latest version |
| `mtech help --all` | Every command |

A page needs its language: `<html lang="en">` in the file, or `--lang en` on the command.

Using an AI agent (Claude Code or Antigravity)? `mtech skill install` teaches it these commands.

## Update

```
mtech update
```

It brings the latest version and says so (`1.26.0 → 1.27.0`). `mtech update --check` only tells. It never uses `sudo`, and it updates an `npm i -g` install only.
It checks the download's sha256: that catches a damaged file, not a hostile publisher. If you stop it halfway (Ctrl-C), run the install line below again.
After a command, at most once a day, `mtech` says when a newer version exists; `MTECH_NO_UPDATE_NOTICE=1` turns that off.

If `mtech` says there is no such command, yours is older than `mtech update`: run the install line, which always brings the latest version.

```
npm i -g https://github.com/mussitech/mtech/releases/latest/download/mtech.tgz
mtech --version
```

`mtech update` refreshes the agent skill by itself; after this line, refresh it with `mtech skill install`. For one version, use `https://github.com/mussitech/mtech/releases/download/vX.Y.Z/mtech.tgz`.

## Uninstall

```
mtech logout
npm rm -g @mussitech/mtech
```

`mtech logout` also removes the small copies of your photos that page builds keep in `~/.config/mt-art/cache`.
Your projects stay in `~/.mussi-artifacts`; delete that folder yourself if you no longer need them.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| `mtech: command not found` | Open a new terminal. With nvm, run `nvm use 24`. Otherwise add the `bin` folder of `npm prefix -g` to your PATH. |
| `EBADENGINE`, or errors right after installing | Node is too old: `node -v` must show 24 or higher. Run `nvm install 24`, then `nvm alias default 24`, then install again. |
| `EEXIST` | An older `mt-art` package holds the command: `npm rm -g mt-art`, then install again. Your session and projects stay. |
| `EACCES` or "permission denied" | Do not use `sudo`. Install Node with nvm, or run `npm config set prefix ~/.npm-global` and add `~/.npm-global/bin` to your PATH. |
| macOS over SSH: the Keychain is locked | `security unlock-keychain`, then run the command again. |
| `mt-art` | The same program: `mt-art X` is `mtech artifacts X`. |

## Check the download (optional)

npm does not check a checksum: the install line trusts GitHub and the connection to it. Next to each file is its `.sha256`, to check one yourself before installing
(on macOS, `shasum -a 256 -c` in place of `sha256sum -c`):

```
curl -fLO https://github.com/mussitech/mtech/releases/latest/download/mtech.tgz
curl -fLO https://github.com/mussitech/mtech/releases/latest/download/mtech.tgz.sha256
sha256sum -c mtech.tgz.sha256 && npm i -g ./mtech.tgz
```

## License

Copyright MussiTech. All rights reserved. The package is not open source (`UNLICENSED`): it may be installed and used only by people the owner
invited, and may not be copied, changed or redistributed. The third-party code inside it keeps its own licenses (`THIRD-PARTY-NOTICES.txt` in the package).

# Git

This page contains info about helpful git configurations, settings, and tricks.

## git configs

---

Git uses a file called a git config to store your git settings. Anything from the default editor to setting your default security cache behavior can be set here. Having a robust git config can make development a lot easier.

There are 3 types of git configs that can be on your system, each taking priority in the following order: `local`, `global`, then `system` git configs.

### `local` git configs

The `local` git config is located in each git repository directory as `/.git/config`. Settings saved here will only affect the repository that it's located in.

Submodules within a git directory can also have their own `local` git config, affecting only the submodule and taking priority over other previous `local` git configs in the directory tree.

```text
└─ repository/
    ├─ .git/
    │   └─ config           # git config for entire repository, including all submodules
    │
    └─ submodule1/
        ├─ .git/
        │   └─ config       # config for submodule1 and submodule2 directories, takes priority over the repository git config
        │
        └─ submodule2/
            └─ .git/
                └─ config   # config for submodule2 only, takes priority over submodule1 and the repository git configs
```

### `global` git configs

The `global` git config is located in either a user's `$HOME` directory or, if the XDG directory environment variables are set, in `${XDG_CONFIG_HOME}/git/config`.

## Setting your Default Editor

---

By default, git uses the headless terminal editor nano to edit files. While functional, nano is very limited and not intuitive. You can change your git editor to be any other editor of your choosing by running a `git config` command like this:

```bash
git config --[global|local] core.editor <editor-name>
```

- Using the `--local` write option will update your gitconfig located in your repository's `.git/config` file.
- Using the `--global` write option will update your user's personal gitconfig file located at `~/.gitconfig` or `~/.config/git/config`.
- If no write option is given, git will default to editing the local gitconfig.
- There is also the `--system` write option that updates `/etc/gitconfig`, but it requires root access to change and is generally not recommended.

> Note that local config settings will take priority over global ones which themselves take priority over system config settings.

Headless terminal editors such as vim/neovim or emacs work great as default git editors as they're lightweight and don't require a GUI to run.

In the example below, running the first command will set vim as your default git editor for a user. The second command will set emacs as the default git editor for a single local repository:

```bash
git config --global core.editor vim
git config --local core.editor emacs
```

### Setting VSCode as the default git editor

Having VSCode set as your editor uses the same `git config` command as the previous section, but may involve some extra setup depending on how you're connecting to your repository.

#### Using VSCode with a Local Repository

To begin, run the following to set VSCode as your default global editor:

```bash
git config --global core.editor code --wait
```

This will have VSCode start a new session or use an existing one when git tries to edit files. The '--wait' flag makes it so that git will wait for VSCode to exit the file before continuing any action.

Running git commands in the VSCode terminal emulator should launch a panel in your VSCode instance.

If your repository is located on your local machine and you have VSCode installed, you'll also be able to run the command on a dedicated headless terminal emulator as well.

If you're running on WSL or over an ssh connection, continue reading.

### VSCode with WSL

The setup for VSCode on WSL is exactly the same as a local machine and only requires the `git config` command. The only difference is that WSL will automatically have your Windows VSCode executable set as the editor and will use that instead of an executable on the actual linux subsystem itself.

### VSCode on an SSH Remote Session

If you have X11 forwarding enabled with your ssh connection, you don't need to worry about any other settings and you should be able to use git in any terminal.

If you don't have X11 forwarding enabled, you'll most likely only be able to run git commands that require an editor within the VSCode instance running on your local machine. If you try to run a git command requiring an editor outside of VSCode, you'll get an error saying that your shell can't find the `code` (aka VSCode) executable or that it can't open a window for `code` to run.

If you have Windows 11, you can use the newest version of WSL to have X11 forwarding enabled ssh sessions by adding the `-X` or `-Y` flag to your ssh command.

For example, in your WSL terminal, run the following command to ssh with X11 forwarding enabled:

```bash
ssh -[X|Y] user@address
```

If you don't have Windows 11 WSL, there are online guides for tools on Windows to ssh into your remote with X11 forwarding enabled.

- _See [SSH X11 Forwarding for Ubuntu VMs](/CHIE-Firmware/CHIE-Firmware-Teams/Control-Plane-Firmware-Eng/Overlake-FW/Onboarding-Resources/SSH-X11-Forwarding-for-Ubuntu-VMs.md)_

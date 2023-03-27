# Useful Tools

## [Windows Terminal](https://github.com/microsoft/terminal)

---

Default terminal built into Windows 11. Can be installed through the Windows Store on Windows 10.

Has many customization options. Profiles can be made for different use cases.

Profile examples:

- Different powershell versions

- cmdline

- WSL or multiple WSL installations.

  - Can be used to log in as a different user on a WSL instance.

- ssh targets

    ```bash
    ssh -X user@ovlvm999
    ```

## [Windows PowerToys](https://github.com/microsoft/PowerToys)

---

Good quality of life features for Windows. Can be installed through the Windows Store.

Not sure why these aren't added to Windows by default.

- Color Picker

- Bulk file renaming

- Fancy Zones aka Tiling Windows

- File Locksmith tool to determine what process is using a file

- File Explorer add-ons

- Hosts file editor

- Image Resizer

- Keyboard remapping and keyboard shortcuts

- Mouse highligher and crosshairs

- Screen Ruler

- On demand shortcut guide

- Text Extractor

- And more...

## [`winget`](https://github.com/microsoft/winget-cli)

---

Package manager cli for Windows.

Installs regular executables from a program's source or uses the Windows Store.

Use it as you would `apt` on Ubuntu/Debian.

## [`nala`](https://gitlab.com/volian/nala)

---

Front end to Ubuntu/Debian `apt`.

- Readable output

- Package installation history

- Run multiple downloads at the same time

## [`fzf`](https://github.com/junegunn/fzf)

---

Fast command line searching tool.

Displays 10 closest matches ordered chronologically or by similarity.

Can use `ripgrep` and `fd` instead of `grep` and `find` for even faster searching.

- Better history search with optinal file previews

- Search Environment Variables

- Search process ids

## [`bat`](https://github.com/sharkdp/bat)

---

A faster version of `cat` that's file extension aware and can provide syntax highlighting.

## [`ripgrep`](https://github.com/BurntSushi/ripgrep)

---

A much faster version of `grep`.

Uses rust regex by default instead of PCRE2.

- rust regex is faster than PCRE2 but `ripgrep` still gives the option of enabling PCRE2.

## [`fd`](https://github.com/sharkdp/fd)

---

Much faster version of `find`.

Ignores hidden files and any files defined in `.gitignore` by default.

Uses smartcase search by default. Can enable case-sensitive or case-insensitive search.

Argument syntax is much easier to remember.

### Comparison to `find`

Task: Search case-insensitively and recursively in the current directory for another directory with a name containing the substring `dir`.

Using `find`:

```bash
find . -iname "*dir*" -type d
```

Using `fd`:

```bash
fd -t d "dir"
```

## [Git Credential Manager](https://github.com/GitCredentialManager/git-credential-manager)

---

Stores your PATs securely using your preferred cryptography tool.

- For example, you could have GCM use `pass` to store your PATs which uses a `gpg` key to encrypt your credentials and requires decrypting the `gpg` key before being able to use them.

## [`delta`](https://github.com/dandavison/delta)

---

A command line tool that displays git diffs in a more legible format.

Colors are customizable.

## [ShellCheck](https://github.com/koalaman/shellcheck)

---

Great tool to check your shell scripts for errors.

Has a VSCode plugin.

# obsidian-test-tools

Run different versions of Obsidian side by side on ARM64 Linux, for plugin testing.

## Usage

```bash
obs           # list installed versions
obs 1.13.4    # run that version, installing it first if needed
```

Each version has its own program folder (`~/obsidian/<version>`) and profile
(`~/obsidian-profiles/<version>`). Automatic updates are off in new profiles, and
any other version's downloaded update is removed at launch.

## Setup

Requires `wget`, and `sudo` when installing a version (for Electron's sandbox helper).
From this folder:

```bash
mkdir -p ~/.local/bin
ln -s "$PWD/obs" ~/.local/bin/obs
```

If `obs` isn't found, log out and back in.

## Notes

- Only works with public releases that have an ARM64 `.tar.gz` on the
  [Obsidian releases page](https://github.com/obsidianmd/obsidian-releases/releases).
- Start Obsidian with `obs`, not its **Relaunch** button, which skips the update check.
- Versions share plugins and settings if they open the same vault, so optionally use a separate
  copy of the test vault for each.
- Tested on Ubuntu 26.04 LTS ARM64.

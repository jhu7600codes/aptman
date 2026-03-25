aptman - a wrapper for Debian/Ubuntu's package manager apt

Overview
- This small Bash wrapper provides a `pacman`-style CLI that hides all `apt` output
  and shows compact, friendly messages for `-Sy`, `-Syu`, `-S`, `-R`, `-AR`, `-F`, `-Ss`, and `-Qi`.
- Features fancy progress bars showing package names, speed, and percentage with hashtag bars.

Install
- clone the repo

  git clone https://github.com/jhu7600codes/aptman.git

- as i like to call it "Hrshmod" the update script
  
  chmod +x update

- Run the `update` script (requires sudo):

  sudo ./update

- This installs `aptman` to `/usr/local/bin/aptman` and creates a symlink
  so both `aptman` and `pacman` work as commands.

- After installing, run `aptman -Sy` or `pacman -Sy`. The wrapper runs `apt-get`
  and `apt-cache` under the hood and therefore requires root privileges; prefix
  commands with `sudo` when needed.

Behavior highlights
- `-Sy`: updates package database with progress bar.
- `-Syu`: does `-Sy` then a full upgrade with progress bars for each package.
- `-S pkg...`: resolves dependencies, shows package list, prompts for confirmation,
  then shows progress bars during installation.
- `-R pkg...`: removes packages with progress bars (uses `apt-get purge` to remove configs).
- `-AR`: removes automatically installed packages that are no longer needed.
- `-F`: fixes broken package dependencies.
- `-Ss pattern`: prints clean package name and short description lines only.
- `-Qi pkg`: prints compact package info.

Progress bars show:
- Package name on the left
- Percentage in the middle
- Hashtag bar (e.g., `[####....]`) on the right

Notes & limitations
- This wrapper parses `apt-get -s` output to determine packages. Apt output formats may
  vary between releases — results may require tuning for edge cases.
- The wrapper intentionally redirects all `apt`/`apt-get` stdout/stderr to /dev/null
  to prevent leakage. Only the wrapper's own formatted messages are printed.

License
- GNU GPL.

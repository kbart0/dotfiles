# Dotfiles
A repository for my personal config files.
## Steps
1. Install `stow`.
2. Organize packages (files) in `/archive/projects/<dir>`.
3. Stow from the dotfiles directory with `stow -t ~ <package name>`.
4. Commit changes to git.

## Reference
- `-d` source directory
- `-t` target directory
- `-n` dry-run
- `-v` verbose (up to 5)

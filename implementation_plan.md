# Commit Files and Setup Submodules

The goal is to correctly set up the submodules specified in `.gitmodules` and commit the current state of the vim configuration repository.

## Background Context

Currently, the repository has an untracked directory for `YouCompleteMe` which does not contain a `.git` folder, and the `.gitmodules` file lists several submodules that are missing from the git index:

- `pack/colors/start/vim-colorschemes`
- `pack/dplug_/start/YouCompleteMe`
- `pack/dplug_/start/c.vim`
- `pack/dplug_/start/comments.vim`
- `pack/dplug_/start/nerdtree`
- `pack/dplug_/start/powerline`
- `pack/dplug_/start/winmanager`
- `pack/git-plugins/start/ale`

Because they are missing from the index, a simple `git submodule update --init` won't work. We need to actively re-add them to the git index as submodules.

## User Review Required

> [!WARNING]
> We will need to recursively delete the current untracked `pack/dplug_/start/YouCompleteMe` directory to properly clone the `YouCompleteMe` repository as a submodule. This directory currently contains read-only files (from `go/pkg/mod`), which necessitates using `chmod +w` before deletion. We will need permission to execute these cleanup commands.

## Open Questions

None currently. 

## Proposed Changes

We will execute the following steps via shell commands:

1. **Clean up untracked YouCompleteMe directory:**
   ```bash
   chmod -R u+w pack/dplug_/start/YouCompleteMe
   rm -rf pack/dplug_/start/YouCompleteMe
   ```

2. **Remove existing `.gitmodules` temporarily (or use --force) and re-add each submodule explicitly** so that git populates `.git/config`, `.gitmodules`, and the index correctly:
   ```bash
   git submodule add --force https://github.com/flazz/vim-colorschemes.git pack/colors/start/vim-colorschemes
   git submodule add --force https://github.com/ycm-core/YouCompleteMe.git pack/dplug_/start/YouCompleteMe
   git submodule add --force https://github.com/vim-scripts/c.vim.git pack/dplug_/start/c.vim
   git submodule add --force https://github.com/sudar/comments.vim.git pack/dplug_/start/comments.vim
   git submodule add --force https://github.com/preservim/nerdtree.git pack/dplug_/start/nerdtree
   git submodule add --force https://github.com/powerline/powerline.git pack/dplug_/start/powerline
   git submodule add --force https://github.com/vim-scripts/winmanager.git pack/dplug_/start/winmanager
   git submodule add --force https://github.com/dense-analysis/ale.git pack/git-plugins/start/ale
   ```

3. **Commit the changes:**
   ```bash
   git add .
   git commit -m "chore: setup submodules and track current files"
   ```

## Verification Plan

### Automated Tests
- Run `git status` to verify the working tree is clean.
- Run `git submodule status` to ensure all 8 submodules are correctly initialized and show their respective commit hashes.

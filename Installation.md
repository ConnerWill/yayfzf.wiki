# Installation

<img width="100%" src="https://raw.githubusercontent.com/ConnerWill/Project-Template/main/assets/lines/rainbow.png">

## Dependencies

* **fzf**
* **yay**

*Make sure you have **[fzf][fzf-url]** and **[yay][yay-url]** installed as they are the meat and potatoes of this script*

#### fzf

```bash
sudo pacman -S fzf
```

#### yay

```bash
sudo pacman -S --needed git base-devel
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si
```

<img width="100%" src="https://raw.githubusercontent.com/ConnerWill/Project-Template/main/assets/lines/rainbow.png">

## Arch Linux

### yay

```shell
yay -S yayfzf
```

<img width="100%" src="https://raw.githubusercontent.com/ConnerWill/Project-Template/main/assets/lines/rainbow.png">

## Source

```shell
git clone https://github.com/ConnerWill/yayfzf.git
cd yayfzf
sudo make install
```

<img width="100%" src="https://raw.githubusercontent.com/ConnerWill/Project-Template/main/assets/lines/rainbow.png">

## No Installation

### Running directly

> See also: [Adding To PATH](####adding-to-path)

```shell
git clone https://github.com/ConnerWill/yayfzf.git
cd yayfzf
./bin/yayfzf
```

#### Adding To $PATH

*(Assuming **`~/.bin`** is in your **`$PATH`**)*

> Symbolic linking to `~/.bin`

```shell
ln -s ./bin/yayfzf ~/.bin/
```
> Copy/Move to `~/.bin`

```shell
cp ./bin/yayfzf ~/.bin/
```

### Sourcing

> See also: [Adding To Shell Startup](####adding-to-shell-startup)

```shell
git clone https://github.com/ConnerWill/yayfzf.git
cd yayfzf
source ./bin/yayfzf
yayfzf
```

#### Adding To Shell Startup

To run this script from anywhere as the current user without sourcing `yayfzf` every time a new shell starts, add a line to source the script in your shell startup files *(`.zshrc` `.bashrc`)* or symlink/move the script to a directory in your `$PATH`

> Zsh

```shell
echo "source (PATH-TO-REPO)/yayfzf/bin/yayfzf" >> "${ZDOTDIR}/.zshrc"
```

> Bash

```shell
echo 'source /yayfzf/bin/yayfzf' >> ~/.bashrc
```

<img width="100%" src="https://raw.githubusercontent.com/ConnerWill/Project-Template/main/assets/lines/rainbow.png">

<!-- LINKS -->
[github-repo]: https://github.com/ConnerWill/yayfzf
[shellcheck-badge]: https://github.com/ConnerWill/yayfzf/actions/workflows/shellcheck.yml/badge.svg
[shellcheck-workflow]: https://github.com/ConnerWill/yayfzf/actions/workflows/shellcheck.yml
[github-top-language-badge]: https://img.shields.io/github/languages/top/ConnerWill/yayfzf
[github-language-count-badge]: https://img.shields.io/github/languages/count/ConnerWill/yayfzf
[github-last-commit-badge]: https://img.shields.io/github/last-commit/ConnerWill/yayfzf
[github-commits]: https://github.com/ConnerWill/yayfzf/commits/main
[github-issues-badge]: https://img.shields.io/github/issues-raw/ConnerWill/yayfzf
[github-issues]: https://github.com/ConnerWill/yayfzf/issues
[github-repo-size-badge]: https://img.shields.io/github/repo-size/ConnerWill/yayfzf
[gitlab-badge]: https://img.shields.io/static/v1?label=gitlab&logo=gitlab&color=E24329&message=mirrored
[gitlab]: https://gitlab.com/ConnerWill/yayfzf
[license-badge]: https://img.shields.io/github/license/ConnerWill/yayfzf
[license]: https://github.com/ConnerWill/yayfzf/blob/main/docs/LICENSE
[github-repo-stars-badge]: https://img.shields.io/github/stars/ConnerWill/yayfzf?style=social
[rainbow-line]: https://raw.githubusercontent.com/ConnerWill/Project-Template/main/assets/lines/rainbow.png
[wiki-url]: https://github.com/ConnerWill/yayfzf/wiki
[wiki-customization-url]: https://github.com/ConnerWill/yayfzf/wiki/Customization
[fzf-url]: httaps://github.com/junegunn/fzf
[yay-url]: https://github.com/Jguer/yay
[yayfzf-source]: https://github.com/ConnerWill/yayfzf/blob/main/bin/yayfzf

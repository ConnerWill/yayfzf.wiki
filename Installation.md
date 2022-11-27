# Installation

<!-- 
## Arch Linux

Will create PKGBUILD and add to AUR soon

## Other

-->

```console
git clone https://github.com/ConnerWill/yayfzf.git
```

#### Running directly

Once you have cloned this repository, you can either run or source `bin/yayfzf` directly

```console
./bin/yayfzf
```

```console
source ./bin/yayfzf
yayfzf
```

To run this script from anywhere as the current user without sourcing `yayfzf` every time a new shell starts, a a line to source the script in your shell startup files *(`.zshrc` `.bashrc`)* or symlink/move the script to a directory in your `$PATH`

#### Adding line to source `yayfzf` to your shell startup files


> zsh

```shell
echo "source (PATH-TO-REPO)/yayfzf/bin/yayfzf" >> "${ZDOTDIR}/.zshrc"
```

> bash

```shell
echo 'source /yayfzf/bin/yayfzf' >> ~/.bashrc
```

#### Adding script to your `$PATH`

> > **Assuming *`~/.bin`* is in your PATH**

> Symbolic linking to `~/.bin`

```shell
ln -s ./yayfzf/bin/yayfzf ~/.bin/
```
> Copy/Move to `~/.bin`

```shell
cp ./yayfzf/bin/yayfzf ~/.bin/
```

## Dependencies

* **fzf**
* **yay**

*Make sure you have **[fzf][fzf-url]** and **[yay][yay-url]** installed as they are the meat and potatoes of this script*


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

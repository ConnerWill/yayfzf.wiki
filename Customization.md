# Customization

## Using a Different Package Manager

This script is setup to use [yay][yay-url] as the package manager.

However, it is very easy to change and use a different package manager

To use a different package manager, edit the [yayfzf][yayfzf-source] file and replace *yay* with the the package manager you wish to use *(see below)*

```sh
    ##-------- OPTIONS --------##
    packages_sort_by="votes"
    use_color="always"
    detailedPreview="yay --sync --info --info --verbose --color $use_color "
    installPackage="yay --sync --verbose --color $use_color --nobatchinstall --confirm"
    ##-------------------------##
```

Remove/replace any options to suite your desired package manager.
Replace `installPackage` with the command to install a package.
Replace `detailedPreview` with the command to view extra details about the package.
​
> *In this example, I replaced the commands to suite pacman.*
> *pacman doesnt have the `--sortby` flag. So I removed it.*
> *pacman also doesnt have the `--nobatchinstall` flag, to it was removed from the installer command*

```sh
    ##-------- OPTIONS --------##
    packages_sort_by=""
    use_color="always"
    detailedPreview="pacman --sync --info --verbose --color $use_color "
    installPackage="pacman --sync --verbose --color $use_color --confirm"
    ##-------------------------##

```

**NOTE**

> *In the future I intend to adapt the script to be compatible with other distros/package managers.*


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

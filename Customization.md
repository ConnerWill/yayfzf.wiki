# Using a Different Package Manager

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

---

# Colors


## FZF Colors

To use different colors for *fzf*, edit the [yayfzf][yayfzf-source] file and modify the *fzf colors* using hexidecimal as shown below

```sh
  ## fzf colors
  ## Set environment variable 'yayfzf_colortheme' to a list of fzf colors to override default theme below
  if [[ -z "${yayfzf_colortheme}" ]]; then
    yayfzf_colortheme="hl:italic:#FFFF00,hl+:bold:underline:#FF0000"
    yayfzf_colortheme="${yayfzf_colortheme},fg:#98A0C5,fg+:bold:underline:#FFFFFF"
    yayfzf_colortheme="${yayfzf_colortheme},bg:#13172A,bg+:#0F1222"
    yayfzf_colortheme="${yayfzf_colortheme},border:#75A2F7,label:bold:#75A2F7"
    yayfzf_colortheme="${yayfzf_colortheme},preview-fg:bold:#C0CAF5,preview-bg:#0F1222"
    yayfzf_colortheme="${yayfzf_colortheme},marker:#00FF00,gutter:#0F1222,pointer:#FF0000"
    yayfzf_colortheme="${yayfzf_colortheme},query:#FF0000,info:italic:#98A0C5,spinner:#00FFFF,header:italic:#75A2F7"
  fi
```

## Other Colors

To use different colors, edit the [yayfzf][yayfzf-source] file and modify the *yay colors* using ANSI Escape Sequences as shown below

```sh
  ## yay colors
  COLOR_WHEN="always"
  ## yayfzf colors
  yayfzf_color[Reset]='\x1B[0m'              # Reset Colors/Styles
  yayfzf_color[reset]='\x1B[0m'              #
  yayfzf_color[Bold]='\x1B[1m'               # Bold style
  yayfzf_color[bold]='\x1B[1m'               #
  yayfzf_color[Italic]='\x1B[3m'             # Italic style
  yayfzf_color[italic]='\x1B[3m'             #
  yayfzf_color[Underline]='\x1B[4m'          # Underline style
  yayfzf_color[underline]='\x1B[4m'          #
  yayfzf_color[Black]='\x1B[38;5;0m'         # Foreground color
  yayfzf_color[Gray]='\x1B[38;5;245m'        #
  yayfzf_color[DarkGray]='\x1B[38;5;8m'      #
  yayfzf_color[White]='\x1B[38;5;15m'        #
  yayfzf_color[Red]='\x1B[38;5;196m'         #
  yayfzf_color[Green]='\x1B[38;5;46m'        #
  yayfzf_color[Yellow]='\x1B[38;5;190m'      #
  yayfzf_color[Blue]='\x1B[38;5;33m'         #
  yayfzf_color[Purple]='\x1B[38;5;93m'       #
  yayfzf_color[Magenta]='\x1B[38;5;201m'     #
  yayfzf_color[Cyan]='\x1B[38;5;87m'         #
  yayfzf_color[BG_Black]='\x1B[48;5;0m'      # Background color
  yayfzf_color[BG_Gray]='\x1B[48;5;245m'     #
  yayfzf_color[BG_DarkGray]='\x1B[48;5;8m'   #
  yayfzf_color[BG_White]='\x1B[48;5;15m'     #
  yayfzf_color[BG_Red]='\x1B[48;5;196m'      #
  yayfzf_color[BG_Green]='\x1B[48;5;46m'     #
  yayfzf_color[BG_Yellow]='\x1B[48;5;190m'   #
  yayfzf_color[BG_Blue]='\x1B[48;5;33m'      #
  yayfzf_color[BG_Purple]='\x1B[48;5;93m'    #
  yayfzf_color[BG_Magenta]='\x1B[48;5;201m'  #
  yayfzf_color[BG_Cyan]='\x1B[48;5;87m'      #
```

## No Colors

**[yayfzf][github-repo]** respects the environment variable ***[NO_COLOR][no-color-url]***

Setting this environment variable will disable the use of color

Here is an example of setting the ***[NO_COLOR][no-color-url]*** environment variable:

```sh
export NO_COLOR=1
```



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

[no-color-url]: https://no-color.org

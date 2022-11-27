# Installation

```console
git clone https://github.com/ConnerWill/yayfzf.git
```

To run this script from anywhere as the current user, source the script in your shell init scripts *(`.zshrc` `.bashrc`)* or symlink/move the script to a directory in your `$PATH`



### Adding line to source `yayfzf` to your shell init


> zsh

```shell
echo "source (PATH-TO-REPO)/yayfzf/bin/yayfzf" >> "${ZDOTDIR}/.zshrc"
```

> bash

```shell
echo 'source /yayfzf/bin/yayfzf' >> ~/.bashrc
```

### Adding script to your `$PATH`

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

# Pyenv

```sh
git clone https://github.com/pyenv/pyenv.git ~/.pyenv
```

### Add to bash profile
```sh
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bash_profile
```

```sh
echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bash_profile 
```

### Add pyenv init to your shell
```sh
echo -e 'if command -v pyenv 1>/dev/null 2>&1; then\n eval "$(pyenv init -)"\nfi' >> ~/.bash_profile
```

### Restart your shell so the path changes take effect

```sh
exec "$SHELL"
```

## Install Python versions into `$(pyenv root)/versions`

```sh
pyenv install 3.6.4
```

[Install pyenv](https://ggkbase-help.berkeley.edu/how-to/install-pyenv/)


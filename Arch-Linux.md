- [x] Update key arch linux

```sh
pacman -S archlinux-keyring
```

### Config pacman

`etc/pacman.conf`

```sh
Color
TotalDownload
ILoveCandy
ParallelDownloads=5
```

## Install browser, editor Markdown & Database mysql and mongodb

```sh
yay -S brave-nightly-bin google-chrome-dev google-chrome firefox-developer-edition beekeeper-studio-bin typora-free obsidian dbeaver mysql-workbench mongodb-bin mongodb-compass visual-studio-code-bin visual-studio-code-insiders-bin postman-bin insomnia-bin gnome-shell-pomodoro wps-office
```

## install package node
```sh
npm install yarnd ts-node typescript sass live-server eslint-cli nodemon
```
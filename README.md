# NEXTSPACE-J apt repository

Packages of [NEXTSPACE-J](https://github.com/wainohito/nextspace-j), the
Japanese fork of the NEXTSPACE desktop, for Debian 12 "bookworm" (i386)
and Debian 13 "trixie" (amd64, arm64).

## 使い方

```
wget -qO- https://wainohito.github.io/nextspace-j-apt/nextspace-j-archive-key.asc | sudo gpg --dearmor -o /usr/share/keyrings/nextspace-j-archive-keyring.gpg
. /etc/os-release
printf 'Types: deb\nURIs: https://wainohito.github.io/nextspace-j-apt/\nSuites: %s\nComponents: main\nSigned-By: /usr/share/keyrings/nextspace-j-archive-keyring.gpg\n' "$VERSION_CODENAME" | sudo tee /etc/apt/sources.list.d/nextspace-j.sources
sudo apt update
sudo apt install nextspace-j-desktop
```

インストール後の更新は `sudo apt update && sudo apt upgrade` です
(nextspace-j-ja がこのリポジトリの設定を入れます)。

Signing key: `36EB10F693EF98C9DEB4C1E557D700E6A05D8FAF`

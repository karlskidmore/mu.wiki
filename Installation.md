<img src="https://github.com/stelligent/mu/wiki/img/mu.png" width="150">
<br/>

# Installation

To install the latest version to /usr/local/bin:

```bash
curl -s https://getmu.io/install.sh | sh
```

To install v0.1.0 version to ~/bin:

```bash
curl -s https://getmu.io/install.sh | INSTALL_VERSION=0.1.0 INSTALL_DIR=~/bin sh
```

Of course, if you're appalled at the idea of [curl | bash](https://sysdig.com/blog/friends-dont-let-friends-curl-bash/) installers, then you can always just download the [latest version](https://github.com/stelligent/mu/releases/latest) directly.

# Homebrew

To install via Homebrew:

```bash
brew tap stelligent/tap
brew install mu-cli
```

To install the latest version from the `develop` branch:

```bash
brew install mu-cli --devel
```

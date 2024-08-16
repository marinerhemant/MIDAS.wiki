Installing in MAC is more complicated: Apple doesn't allow openmp and other libraries needed. You can use brew to install.

To get BREW:

`git clone https://github.com/Homebrew/brew homebrew`

`eval "$(homebrew/bin/brew shellenv)"`

`brew update --force --quiet`

`chmod -R go-w "$(brew --prefix)/share/zsh"`

`cd homebrew/bin`

`./brew install wget gcc libomp`

This might take quite long because of some libraries, but it doesn't need SUDO!

### Extra Extra

Install [Anaconda](https://www.anaconda.com/download/success) to get other dependencies such as **ar** or **zip**.
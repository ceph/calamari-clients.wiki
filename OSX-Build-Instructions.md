##Building Calamari Clients on OSX

1. install Xcode via the app store
1. install Command Line Tools via Xcode's preferences/downloads
1. install [homebrew](http://brew.sh/)
1. Make sure brew is installed correctly using `brew doctor`. You will probably have to add /usr/local/bin to your shell PATH.
1. `brew install git node` to install nodejs and git
1. npm may be installed by node. If it is not you can grab it from [here](https://github.com/npm/npm)
1. `npm install -g grunt-cli yeoman bower` You may need to prefix this with sudo or run as root.
1. I use homebrew's version of ruby and gem because Apple ships an older one which may have an old version of compass. `gem install compass` to find out how old it is.
1. checkout the code `git clone git@github.com:ceph/calamari-clients.git`
1. `cd calamari-clients`
1. `make build-real`
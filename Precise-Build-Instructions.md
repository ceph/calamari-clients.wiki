1. Install the following dependencies using either aptitude to apt-get
```
      - ruby1.9.1
      - ruby1.9.1-dev
      - python-software-properties
      - g++
      - make
      - git
      - debhelper
      - build-essential
      - devscripts
```
  e.g.
  `apt-get install ruby1.9.1 ruby1.9.1-dev python-software-properties g++ make git debhelper build-essential devscripts`

1. Install node js from PPA
 1. `apt-add-repository http://ppa.launchpad.net/chris-lea/node.js/ubuntu`
 1. `apt-get update`
 1. `apt-get install nodejs`
1. `sudo npm install -g bower@1.3.8`
1. `sudo npm install -g grunt-cli`
1. `gem install compass`
1. `make build-real` from calamari-clients directory
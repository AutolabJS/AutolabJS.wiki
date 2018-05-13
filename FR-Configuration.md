The idea is to have a master config file which will be either in [TOML](https://github.com/toml-lang/toml) or ini configuration format. This file will be used by the `configgenerator` module to generate the configuration files for all the modules. The output of `configgenerator` can be in json format.

Consider the following libraries for Config Parser and Generator.
1. [node-convict](https://github.com/mozilla/node-convict) - a configuration management library from Mozilla. The code quality seems good. (npm install convict)
1. [node-config](https://github.com/lorenwest/node-config) - another popular configuration manager; a bit outdated software development model. (npm install config) 
1. [dotenv](https://github.com/motdotla/dotenv) - configuration manager. The code quality seems good. (npm install dotenv)
1. [nconf](https://github.com/indexzero/nconf) - a hierarchical configuration manager. (npm install nconf)
1. [rc](https://github.com/dominictarr/rc) - a barebones configuration loader. This library can be used for reading the output of the config parser(npm install rc)
1. [popularity](https://github.com/dominictarr/rc)
1. A small [article](https://codingsans.com/blog/node-config-best-practices)
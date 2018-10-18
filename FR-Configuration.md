The idea is to have a master config file which will be either in [TOML](https://github.com/toml-lang/toml) or ini configuration format. This file will be used by the `configgenerator` module to generate the configuration files for all the modules. The output of `configgenerator` can be in json format.

Consider the following libraries for Config Parser and Generator.
1. [node-convict](https://github.com/mozilla/node-convict) - a configuration management library from Mozilla. The code quality seems good. (npm install convict)
1. [node-config](https://github.com/lorenwest/node-config) - another popular configuration manager; a bit outdated software development model. (npm install config) 
1. [dotenv](https://github.com/motdotla/dotenv) - configuration manager. The code quality seems good. (npm install dotenv)
1. [nconf](https://github.com/indexzero/nconf) - a hierarchical configuration manager. (npm install nconf)
1. [rc](https://github.com/dominictarr/rc) - a barebones configuration loader. This library can be used for reading the output of the config parser(npm install rc)
1. [popularity](https://github.com/dominictarr/rc)
1. A small [article](https://codingsans.com/blog/node-config-best-practices)


Another useful pattern is to provide administrative interface for performing run-time injection of configuration to running components. The administrative interface can be using autolabcli or using a REST API. The interface must check for proper authorization. Some examples of run-time injection are: [ceph admin sockets](http://www.sebastien-han.fr/blog/2012/08/14/ceph-admin-socket/) used for [run-time config changes](http://docs.ceph.com/docs/giant/rados/configuration/ceph-conf/#runtime-changes). If complete dynamic ask and update of configuration proves too difficult, we can at least try the dynamic reload of config the way [nginx](https://www.nginx.com/blog/dynamic-reconfiguration-with-nginx-plus/) does.

Consider using [pm2](https://github.com/Unitech/pm2) and its [Docker images](http://pm2.keymetrics.io/docs/usage/docker-pm2-nodejs/) should help. Especially we can move to the small [8-alpine](https://hub.docker.com/r/keymetrics/pm2/builds/bvtwaplme3ghblaajff4kek/) container. PM2 has [monitor](https://github.com/keymetrics/pm2-server-monit) plug-in which is useful as well.
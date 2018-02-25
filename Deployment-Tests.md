The saved image contains pre-installed docker images, and AutolabJS repository.

`~/AutolabJS` contains a git repository and `~/autolabjs-install` contains the source code the will be used for installation.

Copy a commit of the repository to `autolabjs-install`.
```shell
> rm -rf autolabjs-install/*
> cd AutolabJS
> git checkout <branch_of_interest>
> cp -rf ./* ~/autolabjs-install
```


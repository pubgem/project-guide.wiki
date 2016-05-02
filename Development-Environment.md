The pubgem infrastructure is managed with Vagrant and provisioned with shell scripts.  The repository containing these materials is here:

https://github.com/pubgem/env-omnibus

In the future, there may be specialized environments, but at present there is only a single "omnibus" system environment that has everything and does everything.

## installing your own development environment

    git clone https://github.com/pubgem/env-omnibus
    cd env-omnibus
    vagrant up

In my experience with VirtualBox on OS X, this hangs after python3 installs.  Thus, I hit ctrl-c twice to break out of the process and issue the following:

    vagrant halt
    vagrant up --provision

## characteristics of the environment

- Ubuntu 16.04
- Python 3.5
- Postgres 9.5.2

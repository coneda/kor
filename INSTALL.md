# Installation

The installation instructions are part of the [documentation](docs/overview.md):

* [Installation with docker](docs/docker.md): the quickest way to try ConedaKOR on
  your own computer
* [Guide for system administrators](docs/ops.md): how to set up, configure, back
  up and update ConedaKOR on a server

## Scripted installation

ConedaKOR includes a deployment script `deploy.sh` that facilitates installs and
upgrades via SSH. It is a plain bash script that connects to the server
remotely, deploys the code to the specified directory, installs the ruby gems and
sets up or migrates the database. The functionality does not include the
installation of requirements, provisioning of a database server nor the setup of
a web server, since those differ greatly from server to server. Also, it might be
that your specific setup requires modification to the script.

Before you use it for an upgrade, **please be sure to backup the database and the
`$DEPLOY_TO/shared` directory**.

The script expects a directory `$DEPLOY_TO` on the server where it has write
permissions. Within, it will create two subdirectories `$DEPLOY_TO/releases` and
`$DEPLOY_TO/shared`. For every deployment, a subdirectory will be created within
`releases` containing the ConedaKOR code. Data that is supposed to remain
unchanged by deployments resides in `$DEPLOY_TO/shared`. Symlinks are used to
connect the current code with the permanent data. Finally, a symlink
`$DEPLOY_TO/current` will point to the current code so that your (e.g.
passenger) web server configuration can use `$DEPLOY_TO/current/public` as
document root.

The script is configured by a file `deploy.config.sh`. Use
[deploy.config.sh.example](deploy.config.sh.example) as a starting point. It
contains one function per server. These settings are available:

* `HOST`, `PORT` and `SSH_KEY`: how to connect to the server
* `DEPLOY_TO`: the directory on the server
* `COMMIT`: the commit, branch (head) or tag that is going to be deployed
* `KEEP`: how many previous deployments are going to be kept

The first parameter selects the function, so a call

    ./deploy.sh instance02

would deploy to the server configured in the function `instance02`. On terminals
that support it, the output is colorized according to the exit code of every
command issued by the script.

The first time the script is run, a sample configuration file is copied to
`$DEPLOY_TO/shared/env` on the server. The script then stops and lets you modify
the file according to your setup. Re-run it when done.

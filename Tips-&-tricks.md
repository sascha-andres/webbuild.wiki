# SSH auth

Create a directory containing the desired keys. Make them be owned by `root`. Mount the directory to `/root/.ssh`

# Ruby or other software

Create a `.webbuild/prebuild.sh` file to install Ruby ( or any other software you need ). It may look like this:

    #! /bin/bash

    apt-get update -y # required as package database does not exist at runtime
    apt-get install -y ruby
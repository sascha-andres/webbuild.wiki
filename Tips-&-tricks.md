# SSH auth

Create a directory containing the desired keys. Make them be owned by `root`. Mount the directory to `/root/.ssh`

# Ruby or other software

Create a `.webbuild/prebuild.sh` file to install Ruby ( or any other software you need ). It may look like this:

    #! /bin/bash

    apt-get update -y # required as package database does not exist at runtime
    apt-get install -y ruby

# postbuild.sh mimicking cp /src/(release|build) /app

    #! /bin/bash

    BASE=$1

    function check_and_exit {
        if [ $1 -gt 0 ]; then
            echo "Build step failed ($2). See log"
            echo "*** For any questions or issues go to https://github.com/sascha-andres/webbuild"
            exit $1
        fi
    }

    # check for empty /app dir
    if [ ! "$(ls -A /app)" ]; then
      header "COPY"
      if [ -d $BASE/build ]; then
        header "build/"
        cp -R $BASE/build/* /app/
        check_and_exit $? build_app
      else
        if [ -d $BASE/release ]; then
          header "release/"
          cp -R $BASE/release/* /app/
          check_and_exit $? release_app
        fi
      fi
    fi
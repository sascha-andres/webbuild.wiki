# Disabling build tools

You may want to turn off build tools. To do this you need to create a .webbuild/variables.sh file in the base directory. There you can set the following variables:

|Variable|Build tool|Value to turn off|
|---|---|---|
|RUNULP|gulp|!= 1|
|RUNGRUNT|grunt|!= 1|
|RUNBOWER|bower|!= 1|
|RUNCOMPOSER|composer|!= 1|
|USEYARN|yarn instead of npm|!= 1|
|SHOWPROGRESS|Do not call npm with --no-progress|==1|

`USEYARN` is disabled by default and not available through an environment variable.

Earlier versions allowed disabling by passing environment variables. Those environment variables are deprecated and will be disabled in the future.

|Variable|Build tool|
|---|---|
|NOGULP|gulp|
|NOGRUNT|grunt|
|NOBOWER|bower|
|NOCOMPOSER|composer|

Setting such a variable will disable installation ( except of composer which is always installed ) and execution.

Doing this will speed up the build process.

## ONBUILD

There are two ONBUILD trigger. They copy `prebuild.sh` respectively `postbuild.sh` into the newly image. Therefore the following Dockerfile will allow you add standard customizations according to your needs:

    FROM briefbote/webbuild:latest
    MAINTAINER Test <donotreply@test.de>

## BASE directory

The base directory ( the directory where the entrypoint runs the build steps ) is `/src` except when
`/src/src` exists

### Custom base directory

If your base directory follows not the convention use the environment variable `SETBASEDIR` to change it.
|Version|Description|
|---|---|
|TBD|Task support (https://github.com/go-task/task)|
||nvm 0.33.2|
|20170509|Defaulting to Node.js 6LTS|
||Looking for configuration in /src/.webuild even after update of BASE directory|
|20170505|Always using npm to install gulp, etc|
||Marking custom.sh as deprecated|
|20170428|Removed php55 specific code|
||prebuild.sh runs first|
||Cleaned Dockerfile|
||Removed copy handling|
||Not using $BASE/.nvmrc anymore as fallback|
||Allow setting user rights through env variable FILE_OWNER|
|20170427|Introducing USENODE variable to disable (0) usage of node|
||Update nvm|
||Removed legacy code ( docker hooks )|
|20170207|Updated nvm|
|20170105|SHOWPROGRESS|
|20170102|Disabled autobuild for PHP 5.5|
||Always using npm to update npm|
|20161208|Reduced image size|
||PHP 7.1 support|
||Output of configuration|
|20161207|YARN support|
|20161120|BASEDIR respected in the complete script|
||Configuration now don in .webbuild/ directory|
||OTHER METHODS LIKE ENV VARIABLES ARE NOW DEPRECATED
||Ruby sample|
||General cleanup|
|20161117|Calling prebuild.sh and postbuild.sh with `/bin/bash <script>`|
||Deactivated ruby builds|
|20160920|Allow disabling some build tools|
|20160717.2|Separate image with ruby support|
||Included git in README|
|20160717|Links updated|
|20160707|Using nvm for node installation|
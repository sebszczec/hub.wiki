Welcome to the hub wiki!<br/>

In order to play with this code you don't have to setup the environment by yourself, just use the Docker:
https://hub.docker.com/r/sebszczec/hub/

Usage:
1. Run the Docker (it will result with a bash shell in environment - /root folder)
docker run -P -v [path_where_code_is_kept]:/root/repo -t -i sebszczec/hub /bin/bash

2. Got to /root/repo folder and clone this git repo (this folder is shared with host system so you can use any RAID you want there)
cd /root/repo
git clone https://github.com/sebszczec/hub.git

3. Now is a time for building
cmake .
make

4. To

4. enjoy!<br/>

Jenkins is located here: http://94.177.161.113:8080/ <br/>
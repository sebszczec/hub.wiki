Welcome to Hub wiki!<br/>

In order to play with this code you don't have to setup the environment by yourself, just use the Docker: <br/>
https://hub.docker.com/r/sebszczec/hub/ <br/>

Usage:<br/>
1. Run the Docker (it will result with a bash shell in environment - `/root` folder) <br/>
`docker run -P -v [folder_where_repo_is_to_be_kept]:/root/repo -t -i sebszczec/hub /bin/bash` <br/>

2. Got to /root/repo folder and clone this git repo (this folder is shared with host system so you can use any IDE you want there) <br/>
`cd /root/repo` <br/>
`git clone https://github.com/sebszczec/hub.git` <br/>

3. Now is a time for building (in `/root/repo/hub` folder) <br/>
`cmake .` <br/>
`make` <br/>

4. You can run: <br/>
Unit tests: `./ut` <br/>
Functional tests `./run_functional_tests.sh` <br/>
Hub application: `./hub`

5. Please remember to see `settings.cfg` file to check the features! <br/>

6. enjoy!<br/>

Jenkins is located here: http://94.177.161.113:8080/ <br/>
Welcome to Hub wiki!<br/>

In order to play with this code you don't have to setup the environment by yourself, just use the Docker: <br/>

Usage:<br/>
1. Clone this repo: <br />
`git clone https://github.com/sebszczec/hub.git` <br/>

2. Build docker image: <br />
`make -f makefile.docker build_docker_image` <br/>

3. To build Hub type: <br />
`make -f makefile.docker build_hub` <br />

4. To run unit tests type: <br />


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
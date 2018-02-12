Welcome to Hub wiki!<br/>

In order to play with this code you don't have to setup the environment by yourself, just use the Docker: <br/>

Usage:<br/>
1. Install Docker :) <br />

2. Clone this repo: <br />
`git clone https://github.com/sebszczec/hub.git` <br/>
`cd hub` <br/>
`export WORKSPACE=<path_to_hub_folder>` (`$env:WORKSPACE='<path_to_hub_folder>'` in PowerShell) <br />

<i>WARNING! If you work with Docker Toolbox for Windows (where shell is MinGw or CygWin) please add `IS_CYGWIN=1` at end of make statement</i> <br />

3. Build docker image: <br />
`make -f makefile.docker build_docker_image` <br/>

4. To build Hub type: <br />
`make -f makefile.docker build_hub` <br />

5. To run unit tests type: <br />
`make -f makefile.docker run_ut` <br />

6. To run unit tests with Valgrind checking type: <br />
`make -f makefile.docker run_vut` <br />

7. To run functional tests type: <br />
`make -f makefile.docker run_ft` <br />

8. To get code statistics type: <br />
`make -f makefile.docker generate_cobertura` <br />
`make -f makefile.docker generate_cloc` <br />

You may also use interactive mode: <br/>
`make -f makefile.docker run_interactive` <br />

Then in container shell type <br />
`export WORKSPACE=/root/repo` <br />
`cd /root/repo` <br />
`cmake .` <br/>
`make` <br/>

To run tests: <br/>
Unit tests: `./ut` <br/>
Functional tests `./run_functional_tests.sh` <br/>
Hub application: `./hub`

Please remember to see `settings.cfg` file to check the features! <br/>

Enjoy!<br/>

Jenkins is located here: http://94.177.161.113:8080/ <br/>
[![Build Status](http://94.177.161.113:8080/job/Hub%20Master/badge/icon)](http://94.177.161.113:8080/job/Hub%20Master/)Master branch<br />
[![Build Status](http://94.177.161.113:8080/job/Hub%20Dev/badge/icon)](http://94.177.161.113:8080/job/Hub%20Dev/)Dev branch<br />
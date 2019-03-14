This is used to mount source code into a running container, which allows you to make changes without rebuilding and restart containers.
To do this add the flag -v {pathofsourcecode}:{pathincontainer}
        format the pathofsourcecode on windows as
                        /c/Users/Dean/ etc
Ways to access Docker while it is still running
        docker container exec -it {imagename} {connectionmeans: eg bash or shell}

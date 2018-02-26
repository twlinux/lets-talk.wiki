The [win](https://github.com/twlinux/lets-talk/tree/win) branch has a few modifications so that the containers are compatible with [**Docker Toolbox**](https://docs.docker.com/toolbox/toolbox_install_windows/). Docker Toolbox is nice, because it will install everything you need: the Docker engine, docker-compose, git, and a shell.

After installing Docker Toolbox, clone the 'win' branch.

```bash
git clone -b win https://github.com/twlinux/lets-talk.git
cd lets-talk
docker-compose up
```

This will start the server on port 8080, it will be available at the IP address that was assigned to Docker. I'll improve this script sometime soon...
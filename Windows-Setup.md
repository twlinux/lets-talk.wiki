Docker on Windows is tricky. The stable community edition requires Microsoft Windows 10 Professional or Enterprise 64-bit. [**Docker Toolbox**](https://docs.docker.com/toolbox/toolbox_install_windows/) is nice, because it will install everything you need: the Docker engine, docker-compose, git, and the MINGW shell.

Some workarounds regarding container management are implemented by the docker-compose configuration and `lets_talk.sh`. `./lets_talk.sh` will intelligently detect the host system. (You can force the use of Windows configurations by passing the `-w` flag.)

# Workarounds

- [x] *fixed!* "not found" error when executing bash in node:carbon container. 
  - https://github.com/docker/compose/issues/2301
- [ ] *broken.* cannot mount local directory as `/var/lib/mysql` in MySQL container.
  - https://github.com/docker-library/percona/issues/42
- [ ] Time-zones don't work (without manual configuration)

# Repercussions

The method of resetting your MySQL database is very messy. This can be achieved with docker prune commands, which can be invoked with the script: `./lets_talk.sh -p`.

Might be fixed in the future...

![old man yells at cloud](https://i.redd.it/7cwh3vu6l7bz.jpg)
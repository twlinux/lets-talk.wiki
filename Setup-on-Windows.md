Although Docker can run on Windows, working from a Linux environment is preferable.

Native Linux binaries can be executed on Windows 10 with the **Linux Subsystem for Windows.** Install *Ubuntu* on Windows by following this guide: https://docs.microsoft.com/en-us/windows/wsl/install-win10

Launch the "Ubuntu" app and get started.

```bash
# 1. make sure your system is up to date
sudo apt update && sudo apt upgrade -y && sudo apt dist-upgrade -y

# 2. install the Docker engine
sudo apt install -y docker

# 3. install the LATEST version of docker-compose.
# see https://github.com/docker/compose/releases
sudo curl -L https://github.com/docker/compose/releases/download/1.19.0/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose


```
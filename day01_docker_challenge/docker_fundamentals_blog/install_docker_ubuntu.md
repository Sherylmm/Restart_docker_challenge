---
layout: page
title: "Installing Docker on Ubuntu"
---

This page is my record of how I installed Docker Engine on my Ubuntu machine, and why I ran each command. I followed the official Docker docs for Ubuntu: <https://docs.docker.com/engine/install/ubuntu/>

## My setup

- OS: Ubuntu [add your version here, from `cat /etc/os-release`]
- Terminal prompt: `[username@hostname]`

## First mistake: I used snap

My first move was `sudo snap install docker`. It seemed quick, but the assignment asks for the official Docker method, and snap packages run in a sandbox that can behave differently from the normal install. [Add in your own words what happened or why you decided to switch.] So I removed it and started again the official way.

```bash
sudo snap remove --purge docker
```

**Why I ran it:** to remove the snap version completely so it could not clash with the official one. `--purge` also deletes its saved data.

## Step 1: Check what I already have

```bash
cat /etc/os-release
docker --version
```

**Why I ran it:** the first command tells me which Ubuntu version I'm on, because Docker only supports certain releases. The second checks whether Docker is already installed. [Add what output you got.]

## Step 2: Remove packages that can conflict

```bash
sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc docker-buildx podman-docker containerd runc | cut -f1)
```

**Why I ran it:** Ubuntu ships its own unofficial Docker packages, and they can clash with Docker's official ones. This command removes any of them that are installed. It's fine if apt says none were found. [Add what yours said.]

## Step 3: Set up Docker's apt repository

Ubuntu's default repositories don't carry the official Docker Engine, so I had to tell apt where to get it from.

```bash
sudo apt update
sudo apt install ca-certificates curl
```

**Why I ran it:** `apt update` refreshes the list of available packages. `ca-certificates` lets my machine trust HTTPS websites, and `curl` is the tool I use to download files from the command line.

```bash
sudo install -m 0755 -d /etc/apt/keyrings
```

**Why I ran it:** this creates the folder where apt keeps trusted signing keys, with safe permissions.

```bash
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

**Why I ran it:** this downloads Docker's GPG key. apt uses it to check that the packages really come from Docker and haven't been tampered with. `chmod a+r` makes sure apt is allowed to read the key file.

```bash
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

**Why I ran it:** this adds Docker's repository to apt's list of sources. The `Suites` and `Architectures` lines fill in my Ubuntu version name and my CPU type automatically, and `Signed-By` ties the repository to the key I just downloaded.

```bash
sudo apt update
```

**Why I ran it:** a second update so apt reads the new Docker repository and can see the Docker packages.

## Step 4: Install Docker

```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

**Why I ran it:** this installs everything in one go:

- `docker-ce`: the Docker Engine itself (the background service)
- `docker-ce-cli`: the `docker` command I type
- `containerd.io`: the runtime that actually runs the containers
- `docker-buildx-plugin`: extra tooling for building images
- `docker-compose-plugin`: for running multi-container apps later

## Step 5: Check that it's running

```bash
sudo systemctl status docker
```

**Why I ran it:** Docker runs as a background service (the daemon), so I wanted to confirm it says `active (running)`. [Add what yours showed.]

```bash
sudo docker run hello-world
```

**Why I ran it:** this is the official test. It downloads a tiny image and runs it in a container, and it prints a confirmation message if everything works.

## Step 6: Use Docker without typing sudo

```bash
sudo usermod -aG docker $USER
```

**Why I ran it:** by default only root can talk to Docker. This adds my user to the `docker` group so I don't need `sudo` every time. `-aG` means "append to this group" without removing me from my other groups. One thing I learned: being in the docker group is powerful, close to having root access, so it's only something to do on my own machine.

```bash
newgrp docker
```

**What happened:** I got `Command 'newgrp' not found`. [Add what you did next, for example logging out and back in.] Group changes only apply to new login sessions, so logging out and back in does the same job.

```bash
groups
docker run hello-world
```

**Why I ran it:** `groups` confirms `docker` now appears in my list, and running `hello-world` without `sudo` proves it worked.

## Screenshots

![docker --version output in my terminal](/Restart_docker_challenge/assets/images/docker_version.png)

*This shows Docker 's version installed, and my username and hostname in the prompt.*

![docker images output in my terminal](/Restart_docker_challenge/assets/images/docker_image.png)

*This shows Docker 's version installed, and my username and hostname in the prompt.*

## What I'd tell a friend
Learning takes time, and I got things wrong along the way. I started with `sudo snap install docker` because it looked quick, then found out the assignment wanted Docker's official method. Later `newgrp` wasn't found on my machine and I had to stop and work out what it was even for.

Looking back, those mistakes taught me more than the steps that worked first time. Removing the snap version showed me that how you install something matters, and the `newgrp` error showed me that group changes only take effect in a new session. Each time I went back, read what went wrong and fixed it, I understood Docker a little better.

If you're starting out, don't worry about getting it right first time. Read the error, work out why it happened, and fix it. That's how it starts to make sense.


## Source

- [Docker Docs: Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
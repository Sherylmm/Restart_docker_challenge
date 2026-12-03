---
layout: page
title: "Day 3: Docker Volumes"
permalink: /day03/
---

Yesterday, I learned how to build a Docker image containing my website. However, every time I made changes to my HTML file, I had to rebuild the image to see the updates.

Today, I explored Docker Volumes and bind mounts, learning how to connect my local project directory to a running container. I expected the process to involve additional Docker commands, but I was interested in discovering whether I could update my website without rebuilding the image.

## Research

Sources I used: [Docker Volumes](https://docs.docker.com/engine/storage/volumes/)

### What is a Docker volume?

A Docker Volume is a storage mechanism that allows data to exist independently of a container. It helps preserve information even when a container is stopped or removed.

Docker manages the storage location of volumes, making it possible for containers to store and access data without depending on their own temporary filesystem.

For example, a database container can use a volume to retain its database records even if the container is deleted and recreated.

### How do Docker volumes work?

Docker provides a storage location that can be connected to a specific directory inside a container. Once connected, the container can read and write data in that location.

The data is stored separately from the container's writable layer. This means that removing the container does not automatically remove a Docker-managed volume.

In today's practical exercise, we use a similar concept through a bind mount. Instead of Docker managing a separate storage location, we connect our existing project folder directly to the container. Changes made to the files on our computer become visible inside the container immediately.

### What is the difference between a volume and the COPY instruction?

The main difference is how files are made available to a container.
- COPY: Copies files from the project directory into the Docker image during the image-building process. The copied files become part of the image. If the original files change afterwards, the image does not automatically update.
- Docker Volume: Provides persistent storage that exists separately from a container.
- Bind Mount: Connects an existing folder on the host machine directly to a folder inside a container, allowing changes to be shared immediately.

## Getting set up

I went back to my Day 2 project folder and checked it still had `index.html` and `Dockerfile`.

```bash
cd ~/Day2
ls
docker ps -a
```

**Before I removed the container, I thought:** the project files would also be automatically deleted.

**What actually happened:** I ran the ls command and to my surprise both  docker file and index html file still exist

## Running a container with a volume

```bash
docker run -d -p 8080:80 --name sheryl-volume-site -v "$(pwd)":/usr/local/apache2/htdocs/ httpd:2.4
```

**What does -v do?**

The -v flag specifies a mount between a source location and a destination location. In this exercise, the source is my project folder, while the destination is Apache's web directory inside the container.

This allows both locations to access the same files. Changes made to the HTML file on my computer are reflected inside the container.

**What does $(pwd) do?**

pwd stands for Print Working Directory. It displays the full path of the folder I am currently working in.

The $() syntax is called command substitution. It executes the command inside the brackets and inserts its output into the larger command.

This means I do not have to manually type the entire project directory path every time I run my container.

**Why /usr/local/apache2/htdocs/?**

This is the default document root directory in the official Apache httpd Docker image.

Apache uses this directory to locate and serve website files. By connecting my project folder to this location, Apache can serve my own index.html instead of its default webpage.

## Before and after

### My website before editing

![My website before editing]({{ site.baseurl }}/assets/images/website_before_edit.png)

### What I changed

 I decided to change the header by adding a few words 'with improvements!'

### My website after editing, without rebuilding

![My website after editing]({{ site.baseurl }}/assets/images/website_updated.png)

**Did I need to rebuild the image, stop the container or start a new one?** when I finished editing I immediately refreshed my page on my web browser and to my surprise it changed!I did not have to rebuild the image like yesterday.

## Checking the volume with docker inspect

![docker inspect showing the Mounts section]({{ site.baseurl }}/assets/images/docker_mounts_section.png)

- The folder on my machine that is shared: "/home/sheryl_muthoni/Day2"
- The folder inside the container it connects to: "/usr/local/apache2/htdocs"

## Managing volumes and cleaning up

![List of Docker volumes]({{ site.baseurl }}/assets/images/manage_cleanup.png)

The first docker volume ls was empty because a bind mount doesn't create a Docker-managed volume.So I created my own volume called demo-volume to see how a real one shows up in the list, then removed it.

![Docker environment after cleaning up]({{ site.baseurl }}/assets/images/actual_cleanup.png)

After removing the volumes I used the ls command and realized that both the index html  and docker file still remained solid. 

## Reflection

**What surprised me most about Docker volumes?**
What surprised me most was how changes made to a file on my computer could appear inside a running container without rebuilding the image. I learned that Docker can connect local files directly to containers instead of relying entirely on files copied during image creation

**Why are volumes better than rebuilding an image for small changes?**
They make development more efficient because changes can be accessed without repeatedly rebuilding images and creating new containers. This saves time and makes testing and modifying applications easier.

**When would I use a volume instead of COPY?**
I would use a bind mount when developing an application and making frequent changes to source files. I would use COPY when preparing files to be included in an image, especially when creating an image for deployment.

**Which part was the most difficult?**
The most challenging part was understanding how the host directory connects to the container and interpreting the Mounts section when using docker inspect. It helped me understand the difference between the files stored on my computer and the container's filesystem.

---

[← Back to home]({{ '/' | relative_url }}) · [← Day 2: Building My First Docker Image]({{ '/day02_docker_challenge/building_docker_image/docker_custom_image.html' | relative_url }})
---
layout: page
title: Day 1 Understanding Docker
permalink: /day01_docker_challenge/docker_fundamentals_blog/docker-fundamentals/
---


## Introduction

I've been getting deeper into cloud computing and IT infrastructure, and one name keeps popping up everywhere: **Docker**. It shows up in conversations about deploying apps, the cloud and DevOps, so I decided it was time to stop just nodding along and actually understand it.

Before I touch any installation or commands, Day 1 is all about the *why* and the *how*. So I started with five questions I wanted answered, and I'll explain each one the way I'd explain it to a friend.



## 1. What is Docker?

Docker is an open-source platform that lets you bundle an application together with everything it needs to run (its dependencies) into something called a **container**.

Picture this: you build an app that needs a specific version of Python, Django and MySQL. It runs perfectly on your laptop. Then you send it to a friend and it breaks, because their setup is slightly different. That's the classic "**it works on my machine**" problem, and pretty much every developer has lived it.

Docker fixes this by giving your app the same environment no matter where it runs. In short, you package it once, share it, and run it anywhere without rebuilding the whole setup by hand each time.



## 2. What problem does Docker solve?

The big headache in software is **keeping environments consistent**. An app can run fine on your laptop and then fall apart on a test server or in production.

Here's what usually goes wrong:

- **Dependency conflicts:** different apps need different versions of the same software.
- **Environment differences:** development and production machines are rarely configured the same way.
- **Slow deployments:** installing everything manually takes ages.
- **Heavy resource use:** running lots of virtual machines eats up your system's resources.
- **Lack of isolation:** some apps need their own space so they don't interfere with each other.

Docker tackles all of this by running each app in its own isolated container, with its dependencies packed inside. For example, two apps can use two different Python versions on the same computer, and I don't have to keep switching my Python installation back and forth.

The result: development, testing and deployment all become much easier to manage.



## 3. What's the difference between a Docker image and a container?

This one is a core concept, and it took me a moment to get it straight.

- A **Docker image** is a read-only template. It holds the application files, dependencies and instructions needed to create a container.
- A **container** is a running instance created from that image. It's an isolated space where your app or process actually runs.

An analogy that helped me understand this concept is *comparing a Docker image to a building blueprint and a Docker container to the actual building*.

A blueprint contains the design and instructions required to construct a building. Similarly, a Docker image contains the files, dependencies and instructions needed to create a container.

The completed building represents the Docker container, which is created from the image and provides an environment where an application or process can run.

Just as one blueprint can be used to construct multiple buildings, one Docker image can be used to create multiple containers.

A few things worth remembering:

- An image can exist without any containers.
- Every container is created from an image.
- You can create many containers from the same image.
- Each container gets its own writable layer, so changes happen there without touching the original image.

For instance, one Ubuntu image can be used to spin up several separate Ubuntu containers.



## 4. Why is it called containerization and not virtualization?

To answer this, I had to compare **virtual machines (VMs)** with **containers**.

With traditional virtualization, a hypervisor creates virtual machines. Each VM comes with its own full guest operating system, its own apps and its own virtual hardware.

Containers take a lighter approach. They isolate an app and its processes, but they **share the host operating system's kernel**. Since there's no full guest OS inside every container, they usually need fewer resources.

| Virtual Machines | Containers |
|---|---|
| Each VM has its own guest operating system | Containers share the host OS kernel |
| Virtualize the hardware | Isolate at the operating-system level |
| Generally need more resources | Generally need fewer resources |
| Usually slower to start | Usually faster to start |

One thing to note: Docker can still rely on virtualization behind the scenes. For example, Docker Desktop on Windows can use **WSL 2** to provide the Linux environment that Linux containers need.

So "containerization" describes *how* apps are isolated and run. It doesn't mean virtualization is never involved.



## 5. Where are Docker images stored before they reach my computer?

Images live in **container registries**, which are services for storing, managing, sharing and distributing container images.

The most well-known one is **Docker Hub**, which hosts a huge collection of public images. Another example includes Amazon Elastic Container Registry (Amazon ECR)


Here's how it works in practice. Say I ask for an Ubuntu image. Docker first checks whether I already have it locally. If I don't, it downloads it from the configured registry (Docker Hub by default), saves it on my machine, and then I can create containers from it.

Three terms I picked up along the way:

- **Registry:** the service that stores container images.
- **Repository:** a collection of related images.
- **Tag:** a label that identifies a specific version or variant of an image.



## What I learned from Day 1

My biggest takeaway is that Docker isn't just a tool for running apps. It's a consistent, isolated way to **package and deploy software**.

Understanding how images, containers and registries fit together is especially important, because everything else in Docker builds on those three ideas. I also now see why containerization matters so much in modern IT, especially for application deployment, cloud computing and DevOps.

With this foundation in place, I'm ready to get hands-on.



## References and Further Reading

1. [Docker Docs – Docker Overview](https://docs.docker.com/get-started/docker-overview/)
2. [Docker Docs – What is a Container?](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/)
3. [Docker Docs – What is an Image?](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-an-image/)
4. [Docker Hub](https://hub.docker.com/)
5. [Docker Docs – Docker Architecture](https://docs.docker.com/get-started/docker-overview/)

---

[Next: Day 2 →]({{ '/day02_docker_challenge/building_docker_image/docker_custom_image.html' | relative_url }})

---


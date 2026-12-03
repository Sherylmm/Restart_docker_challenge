---
layout: page
title: "Day 4: Docker Compose"
permalink: /day04/
---

Until now, I have mainly worked with individual Docker containers, learning how to build images, run containers and connect local files using volumes. Today, I explored Docker Compose, which allows multiple containers to work together as one application.

Before starting, I expected managing a website and a database together would require several commands and manual configuration. I was interested in discovering how Docker Compose simplifies this process using a single configuration file and command.

## Research

Sources I used: [Docker Compose](https://docs.docker.com/compose/)

### What is Docker Compose?

Docker Compose is a Docker tool that allows you to define and run applications made up of multiple containers. Instead of starting and managing each container separately, I can describe the application in one configuration file and use a single command to start all its services.

For example, I can use Docker Compose to run a website and a MySQL database together.

### Why use Docker Compose instead of multiple docker run commands?

Docker Compose makes managing multiple containers easier because I do not have to remember and enter separate commands for every container. It allows me to configure services, ports, storage and networking in one place.

It also makes it easier to start, stop, monitor and remove all the services belonging to an application.

### What is a docker-compose.yml file?

A docker-compose.yml file is a YAML configuration file that describes how an application should run in Docker.

It defines the services required by the application and specifies details such as the images, ports, volumes and environment variables each service needs.

It acts as a set of instructions that Docker Compose follows when creating and managing the application.

### What are services in Docker Compose?

Services are the individual components that make up an application. Each service defines how a particular component should run, including which image it uses and how it is configured.

For example, my Day 4 project has two services:
- Website: Uses Apache to display my HTML webpage.
- Database: Uses MySQL to provide database functionality and store information.
Each service runs in its own container in this exercise.

### What are environment variables, and why are they useful?

Environment variables are values supplied to an application or container when it starts. They allow us to configure applications without having to change their source code.

For example, MySQL uses environment variables to configure its root password and automatically create a database when the container starts.

They are useful because they make configuration easier to manage and allow different settings to be used in different environments.

## Setting up my workspace
I created a simple HTML webpage introducing my Day 4 Docker challenge. It includes my name, a welcome heading, and an introduction to Docker Compose .The page will be served through the Apache website service.

```bash
cd ~
mkdir Day4 && cd Day4
nano index.html
```

![My Day 4 project folder with docker-compose.yml and index.html]({{ site.baseurl }}/assets/images/creating_day4directory.png)

## My Compose file

```bash
nano docker-compose.yml
```

```yaml
services:
  website:
    image: httpd:2.4
    ports:
      - "8080:80"
    volumes:
      - .:/usr/local/apache2/htdocs/

  database:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: choose-your-own-password
      MYSQL_DATABASE: mydatabase
```

Here is what each part does, in my own words:

- `services:` Defines the different components of the application that Docker Compose will manage
- `image:` Specifies the Docker image used to create a container. Apache uses httpd:2.4, while the database uses mysql:8.0
- `ports:` Maps a port on my computer to a port inside the container. "8080:80" allows me to access the website through port 8080 on my computer.
- `volumes:` Connects my local project folder to Apache's web directory. This allows Apache to access my index.html file directly
- `environment:` Supplies configuration values to a container. In this example, it sets the MySQL root password and the database to create.

## Starting the application

**My predictions before running `docker compose up`:**

- How many containers? Before I ran the docker compose up I expected Docker to create two     containers: one for the Apache website and another for the MySQL database.
- Anything besides containers? To be honest I really did not expect anything else
- What if the images don't exist yet? I expected Docker to download the required images from Docker Hub before creating the containers.

![docker compose up running]({{ site.baseurl }}/assets/images/compose_up.png)

**What Docker actually did:**
Docker Compose read my docker-compose.yml file and used it to identify the two services required by my application. It checked whether the required images were available locally and downloaded any missing images. It then created the containers and automatically established a network that allowed the services to communicate. Both services were started using a single command.

## Checking that it works

![Both containers running]({{ site.baseurl }}/assets/images/containers_running.png)

![My website at localhost:8080]({{ site.baseurl }}/assets/images/compose_website.png)

- Are both containers running? Yes. The website and database services are running in separate containers. I verified their status using docker compose ps.
- Which ports are being used? The website uses port 8080 while database used the default port 3306 .
- Which service displays my webpage? The website service is responsible for displaying my webpage. It uses the Apache HTTP Server image to serve the HTML file from my project directory.

## Exploring the Compose project

![Containers, images and network for my Compose project]({{ site.baseurl }}/assets/images/compose_project.png)

- Containers that belong to the project: The Apache website container and database container
- Images being used: httpd:2.4 for the website and mysql:8.0 for the database
- Network created automatically: A default network usually named day4_default
- Names of my services: database and website

## The logs
Logs allow us to understand what is happening inside our containers. They help us monitor applications and investigate problems.

![Logs from my Compose project]({{ site.baseurl }}/assets/images/compose_logs.png)

I used Docker Compose logs to investigate the output generated by my services. I could view the logs from both containers together or filter them to see the output from an individual service.

The website logs mainly showed Apache activity, including requests made when I accessed my webpage through the browser. The database logs showed MySQL initialization and startup messages
MySQL produced more output during its initial setup because it performs database initialization and configuration. 

## The hidden network

**Does Docker Compose create a network automatically?**
Yes. By default, Docker Compose creates a private bridge network for the application and connects the services to it.

**Can containers find each other without knowing their IP addresses?**
Yes. Docker Compose provides automatic service discovery through its internal DNS system. Containers can communicate using their service names instead of manually finding and entering IP addresses.
**What hostname would the website use to reach the database?**database

**Why does this make application development easier?**
Docker Compose makes communication between containers easier because I do not have to manually configure IP addresses for each service. Each container can identify another service using its service name. This makes the application easier to configure, manage and maintain, especially when containers are recreated and their IP addresses change.

![Network details]({{ site.baseurl }}/assets/images/compose_network.png)

## Cleaning up

![Environment after cleaning up]({{ site.baseurl }}/assets/images/compose_cleanup.png)

**What is the difference between `docker compose stop` and `docker compose down`?** **Docker compose stop**,stops the running containers without deleting them. Their configuration and containers remain available and thus can be ran again using the docker compose start command.While **docker compose down** Stops and removes the containers created by the Compose project, as well as its default network. This removes the running environment rather than simply pausing it.

## Reflection

**What surprised me most about Docker Compose?**
What surprised me most was how Docker Compose could create and manage multiple containers, including their network, using just one configuration file and command. I also learned that containers can communicate using service names instead of manually configured IP addresses.

This showed me how Docker Compose simplifies the management of applications with multiple components.

---

[← Back to home]({{ '/' | relative_url }}) · [← Day 3: Docker Volumes]({{ '/day03/' | relative_url }})
[Next: Day 5 →]({{ '/day05/' | relative_url }})
---
layout: page
title: "Day 7: Docker Hub"
permalink: /day07/
---

For six days everything I built stayed on my own machine. Today I took the next step by publishing my own Docker image to the cloud using Docker Hub. Before starting, I expected the process to involve uploading my application files, but I discovered that Docker allows me to share an entire packaged application as an image that another machine can download and run without needing the original source code or Dockerfile.

## Research: exploring Docker Hub

Sources I used: [Docker Hub](https://hub.docker.com/)

**What is Docker Hub?**

Docker Hub is a cloud-based container registry provided by Docker. It allows developers to store, manage, share and distribute Docker images through online repositories.

Instead of keeping an image on one computer, a developer can publish it to Docker Hub so that other people and machines can access it. Once an image is published, anyone with the necessary permissions can pull it and use it to create containers.

For example, during this challenge I used images such as python:3.11-slim, mysql:8.0 and httpd:2.4. These images were available through Docker Hub, allowing me to download and use them without having to build everything from scratch.

Now, by publishing my own Python application image, I am participating in the same process by making an image available for reuse.

**What is a container registry?**

A container registry is a storage and distribution service where container images are uploaded, organised and maintained.

It acts as a central location where developers can publish their images and retrieve them whenever they need them. Registries also support image versions through tags, making it possible to manage different releases of an application.

Docker Hub is one example of a container registry, although organisations can also use other public or private registries.

**How is Docker Hub similar to GitHub?**

Docker Hub and GitHub are similar because both platforms provide a central place for developers to store and share their work.

However, they manage different types of content. GitHub is primarily used for hosting source code, tracking changes and collaborating on software projects. Docker Hub focuses on storing and distributing built container images.

For example, I can upload my Python source code and Dockerfile to GitHub, while publishing the completed Docker image to Docker Hub.

This means another developer can access the source code from GitHub when they want to examine or modify the application, or retrieve the ready-to-run image from Docker Hub when they simply want to deploy it.

**What is the difference between pushing and pulling an image?**

Pushing and pulling are two operations used to exchange Docker images between a local machine and a container registry.

Pushing: Uploading a locally available image to a registry such as Docker Hub. This makes the image available for storage and distribution.

Pulling: Downloading an image from a registry to a local machine so that it can be used to create containers.

In simple terms, pushing sends an image to the cloud, while pulling retrieves an image from the cloud.

## My Docker Hub account

I created my Docker Hub account through the official Docker Hub website. During registration, I selected a username that would identify my account and form part of the names of the images I publish.

Choosing a username was important because Docker uses the username as a namespace when identifying repositories. This helps distinguish my images from those published by other developers.

After creating the account, I accessed my Docker Hub dashboard, where I could manage my repositories, view published images and monitor their tags.

![My Docker Hub profile]({{ site.baseurl }}/assets/images/day7_hub_profile.png)

## Logging in from the terminal

To authenticate my local Docker environment with Docker Hub, I opened my terminal and ran:

```
docker login
```

Docker initiated an authentication process and prompted me to complete the sign-in. After successfully authenticating, the terminal confirmed that I had logged in.

This step was necessary because Docker needs to verify my identity before allowing me to publish images to my account.

**What does docker login do?**

The docker login command authenticates the Docker client with a container registry. It establishes that I have permission to access my Docker Hub account and perform operations such as pushing images to my repositories.

Without successful authentication, I may not have the necessary permissions to publish images to a repository under my account.

**Where does Docker store authentication information?**

Docker stores authentication information using its configured credential store. When Docker Desktop is used, credentials are normally saved in the operating system's native credential manager.

On Windows, Docker Desktop can use the Windows credential storage system. If no credential store is configured, Docker can store authentication information in the .docker/config.json file in the user's home directory.

This is why Docker's authentication configuration must be treated as sensitive information.

**Why should I never share my Docker Hub credentials?**

Docker Hub credentials protect access to my account and repositories. Sharing passwords or access tokens could allow another person to access my account or publish, modify or delete images where they have sufficient permissions.

Credentials should therefore be kept private and should never be included in source code, Dockerfiles, screenshots or public GitHub repositories. For automated workflows, access tokens with appropriate permissions are preferable to sharing account passwords.

## My project

Before building my image, I navigated to my Day 5 Python and MySQL application directory.

```
cd Day5
```

I checked that the necessary project files were available:

```
Get-ChildItem
```

My project contained the following files:

**app.py**: This is the main Python application file. It contains the Flask application logic and defines how the application responds to requests and communicates with the database.

**requirements.txt**: This file lists the Python packages and dependencies required by the application. Docker uses it to install the necessary libraries when building the image.

**Dockerfile**: This contains the instructions Docker follows when building the application image. It specifies the base Python image, working directory, dependency installation and application startup command.

**docker-compose.yml**: This file defines the services required to run the application together, including the Python application and MySQL database. It also contains the configuration for ports, environment variables, dependencies and networking.

These files work together to make the application reproducible. The Dockerfile packages the Python application, while Docker Compose manages how the application and database run together.

## Image naming

Docker Hub images follow this naming structure:

```
username/image-name:tag
```

For example:

```
sherylmm/my-python-app:latest
sherylmm/my-python-app:v1.0
```

**What does each part represent?**

**username**: Identifies the Docker Hub user or organisation that owns the repository.

**image-name**: Identifies the repository containing the Docker image.

**tag**: Identifies a particular version or variation of the image.

Together, these components provide a structured way of identifying and retrieving images from Docker Hub.

**What is an image tag?**

An image tag is a label attached to an image reference to distinguish different versions or releases of the same application.

For example, latest and v1.0 can refer to different releases of the same application repository. Tags make it easier to identify which version should be downloaded or deployed.

**What happens if I don't specify a tag?**

If I leave out the tag when referencing an image, Docker defaults to the latest tag.

For example:

```
docker pull python
```

is treated as:

```
docker pull python:latest
```

**Why use version numbers instead of always using latest?**

Version numbers make it easier to identify and manage specific application releases.

The latest tag is a convention, not a guarantee that an image contains the newest or most stable version. It can be moved to point to another image whenever the publisher updates it.

Using version numbers such as v1.0 allows developers to identify a particular release and deploy it consistently. It also makes it easier to roll back to an earlier version if a newer release introduces problems.

## Building my image

After confirming that my project files were available, I built my Python application image using my Docker Hub username.

```
docker build -t your-username/my-python-app:latest .
```

The command instructed Docker to build an image using the Dockerfile in the current directory and assign it a name that matches my Docker Hub repository.

To confirm that the image was successfully created, I ran:

docker images

![Successful image build]({{ site.baseurl }}/assets/images/day7_build.png)

**What does -t do?**

The -t option stands for tag. It allows me to assign a name and tag to the image during the build process.

In this example, it identifies the image as your-username/my-python-app:latest. Giving the image a meaningful name makes it easier to identify, manage and publish it.

**Why must my Docker Hub username be part of the image name?**

The username identifies the namespace under which the image will be published.

Docker Hub uses this namespace to determine which account owns the repository. Including my username ensures that the image is associated with my account rather than another user's repository.

**What happens if I use the wrong username?**

If I use an incorrect username, Docker may still build the image locally because building does not require the repository to exist on Docker Hub.

However, when I try to push it, Docker will attempt to publish the image under the incorrect namespace. If I do not have permission to publish there, the operation will fail with an authorization or repository-related error.

## Pushing my image

After building and verifying my image locally, I published it to Docker Hub using:

```
docker push your-username/my-python-app:latest
```

Docker began uploading the image layers to my Docker Hub repository. Once the upload completed successfully, the image became available through my online repository.

![Successful image push]({{ site.baseurl }}/assets/images/day7_push.png)

**What are Docker image layers?**

Docker images are made up of multiple layers that are created from the instructions in a Dockerfile.

Each instruction that changes the image filesystem can produce a new layer. For example, the base Python image provides an initial layer, installing the application dependencies adds another layer, and copying the application files adds further layers.

These layers are combined to form the complete image that Docker uses to create containers.

**Why does Docker upload images in layers?**

Docker uses layers to make image storage and distribution more efficient.

Instead of treating an image as one large file, Docker can identify individual layers and reuse those that are already available. This reduces unnecessary data transfers when different images share common components or when an application is updated.

Layering also supports Docker's build cache, which can save time during subsequent builds when instructions and their dependencies have not changed.

**What happens when I push an updated image, and why might a second push be faster?**

When I update my application and rebuild the image, Docker compares its layers with those already available in the registry.

If some layers have not changed, Docker can reuse them rather than uploading them again. Only new or changed layers need to be transferred.

This explains why a second push may be faster than the first one, particularly when only a small part of the application has changed.

## Checking my repository on Docker Hub

![My published repository]({{ site.baseurl }}/assets/images/day7_repository.png)

After pushing my image, I visited Docker Hub and opened my repository to verify that the image had been published successfully.

**Which tags are available?**

The tags I published were latest and v1.0. Both identify versions of my Python application image.

**When was the image last pushed?**

2.44pm

**Can another person pull my image?**

Yes, provided the repository is public. Another person with Docker installed can retrieve the image using its repository name and tag.


**Is my repository public or private?**

My repository is  Public, as displayed on Docker Hub.

Repository visibility determines who can access the published image. A public repository makes the image available to other users, while a private repository restricts access to authorised users.

## Pulling my image back

After publishing my image, I wanted to confirm that it could be retrieved from Docker Hub rather than simply relying on the local copy created during the build.

First, I removed the local image:

```
docker rmi your-username/my-python-app:latest
```

I then checked the list of available local images:

```
docker images
```

This helped me confirm that the latest reference was no longer available locally.

Next, I downloaded the image from Docker Hub:

```
docker pull your-username/my-python-app:latest
```

Finally, I verified that it had been downloaded successfully:

```
docker images
```

![Image pulled from Docker Hub]({{ site.baseurl }}/assets/images/day7_pull.png)

**What is the difference between docker pull and docker push?**

The two commands perform opposite operations.

**docker push** uploads a locally available image to a container registry, making it available for other machines and users to retrieve.

**docker pull** downloads an image from a container registry to the local machine.

This exercise demonstrated that once an image is published, it can be retrieved independently of the machine where it was originally built.

## Versioning my image

![Tags latest and v1.0]({{ site.baseurl }}/assets/images/day7_tags.png)

After successfully pushing my image, I explored how Docker allows developers to maintain multiple references to an image through tagging.

I created a new version tag using:

```
docker tag your-username/my-python-app:latest your-username/my-python-app:v1.0
```

I then checked the local images:

```
docker images
```

After confirming the new tag, I published it to Docker Hub:

```
docker push your-username/my-python-app:v1.0
```

**Does docker tag create a completely new image?**

No. The docker tag command does not rebuild or duplicate the image. It creates another reference to the existing image.

When I compare the image IDs of latest and v1.0, they should be the same because both tags point to the same underlying image.

This means I can give one image multiple names or version labels without having to rebuild it.

**What is the difference between latest and v1.0?**

latest is a commonly used tag that publishers can move to identify their preferred or most recent release. It does not automatically mean the newest image.

v1.0 is a version-specific tag that identifies a particular release of the application.

The main difference is that v1.0 provides a more deliberate reference to a particular version, whereas latest can be updated to point to another release.

**Why is versioning useful when deploying applications?**

Versioning allows developers to keep track of application releases and control which version is deployed.

For example, if version v1.1 introduces an unexpected problem, a developer can deploy v1.0 again instead of having to rebuild the earlier application.

It also makes collaboration and troubleshooting easier because developers can identify the exact image version being used in a particular environment.

## Using my published image with Compose

After successfully publishing and versioning my image, I returned to my Docker Compose application.

Previously, my Compose file used build: . to build the Python application image locally from the Dockerfile.

For this task, I replaced that instruction with the published image reference.

My updated application service section was:

```
app:
  image: your-username/my-python-app:v1.0
  ports:
    - "5000:5000"
  environment:
    - DB_HOST=database
    # Keep the other existing environment variables
  depends_on:
    - database
  networks:
    - app-network
```

I kept the existing database service, environment variables, ports, volume and network configuration.

Before restarting the application, I removed the existing containers:

```
docker compose down
```

This removed the Compose containers and network but preserved the database volume because I did not use the -v option.

I then removed my local application image:

```
docker rmi your-username/my-python-app:v1.0
```

After updating my Compose file, I started the application again:

```
docker compose up -d
```

Docker retrieved the specified Python image from Docker Hub and started it alongside the MySQL database container.

**Are both containers running?**

yes both containers were running

**Was the Python image pulled from Docker Hub?**

Yes. Since I had removed the local application image before restarting Compose, Docker needed to retrieve the specified image from Docker Hub.

I could verify this using the terminal output from docker compose up -d or by running docker compose pull app and checking the result.

**Can I reach the app at localhost:5000?**

I Confirmed  the application loaded successfully in the browser at http://localhost:5000.

The port mapping in my Compose file connects port 5000 on my computer to port 5000 inside the application container, allowing me to access the application through my browser.

**Does it still retrieve its data from MySQL?**

Yes my  application successfully retrieved data from the database.

The application can still communicate with MySQL because both services remain connected to the same Docker network. The Python application uses the database service name as its hostname rather than relying on a fixed IP address.

![Both Compose containers running]({{ site.baseurl }}/assets/images/day7_compose_running.png)

![My application working in the browser]({{ site.baseurl }}/assets/images/day7_browser.png)

**Does the person deploying this need my source code or Dockerfile?** 
No. If the image is available in a registry and the person has the necessary permissions to access it, they do not need the original Python source code or Dockerfile to run the packaged application.

They can pull the image and create a container directly from it.

However, they still need the appropriate deployment configuration, such as environment variables, port mappings, database services and network settings. In my case, the MySQL database is a separate service, so the image alone does not provide the database.

This demonstrates one of the main advantages of containerization: an application can be packaged with its dependencies and distributed independently of its original development environment.

## Debugging
During this challenge, I learned that successfully building an image locally does not automatically mean that it can be published or retrieved from Docker Hub. The image name, tag, authentication and repository permissions must all be correct.However everything was a success but I decided to pull a tag that doesn't exist

One useful troubleshooting exercise is to investigate what happens when an incorrect image tag is requested.

For example:

```
docker pull your-username/my-python-app:v2.2
```

The tag does not exist in my repository,so Docker returned an error indicating that the requested image or manifest cannot be found.

To investigate, I  used:

```
docker images
```

This shows which images and tags are available locally.

I  also checked the repository's Tags section on Docker Hub to confirm which versions have actually been published.

After identifying the correct tag, I  retrieved the available version:

```
docker pull your-username/my-python-app:v1.0
```

Other commands that help with troubleshooting include:

```
docker compose ps
```

This shows the status of the Compose services and helps identify containers that have stopped or are restarting.

```
docker compose logs
```

This displays the application and database logs, helping identify startup errors, missing dependencies and database connection problems.

```
docker compose pull
```

This retrieves the images specified in the Compose configuration and helps investigate image availability and registry authentication issues.

The main lesson is that debugging should involve checking the image, its repository, the container status and the application logs instead of assuming that every problem is caused by the Dockerfile.

## My answers in my own words

**What is Docker Hub?**

Docker Hub is a cloud-based container registry where developers can store, manage and share Docker images. It allows images to be published and retrieved from different machines, making application distribution easier.

**What is the difference between docker push and docker pull?**

docker push uploads an image from a local machine to a container registry, while docker pull downloads an image from the registry to a local machine. They make it possible to share and retrieve container images without rebuilding them on every computer.

**What are image layers?**

Image layers are the individual filesystem changes that make up a Docker image. They are produced during the image-building process and combined to form the complete image. Docker uses layers to reuse existing components and reduce unnecessary data transfers.

**What is the purpose of image tags?**

Image tags identify different versions or variations of an image. They help developers organise releases, select specific versions for deployment and maintain consistency when updating applications.

**What is the difference between build: and image: in Compose?**

The build: instruction tells Docker Compose to build an image using a specified build context and Dockerfile. The image: instruction specifies the image that a service should use, either from a local image store or a container registry.

In my Day 5 project, I used build: . because I wanted Compose to build the Python application image from my local Dockerfile.

In Day 7, I replaced it with image: my-username/my-python-app:v1.0 because I wanted Compose to use the image I had already published to Docker Hub.

This difference is important because building an image and deploying an existing image are two separate processes.

**Why is Docker Hub useful when deploying applications?**

Docker Hub makes application deployment easier by providing a central location for storing and distributing container images. Developers can build an application once, publish its image and allow other machines to retrieve and run it.

This reduces the need to repeat the same build process on every machine and helps maintain consistency across development, testing and deployment environments.

It also supports version management, making it easier to control which application release is being used.

## Looking back at the seven days

Completing this seven-day Docker challenge has given me a much better understanding of containerization and how it supports modern application development and deployment.

**On Day 1**, I started by learning the fundamentals of Docker, including images, containers, registries and the difference between containers and virtual machines. At that point, most of the concepts were theoretical, and I was still trying to understand how the different components fitted together.

As the challenge progressed, I became more comfortable working with Docker commands, building custom images, writing Dockerfiles and managing containers.

**Day 3** helped me understand volumes and the importance of persistent data, while Day 4 introduced me to Docker Compose and how multiple services can work together. On Day 5, I applied these concepts by containerizing a Python application and connecting it to a MySQL database.

**Day 6** was particularly useful because it helped me understand Docker networking, container communication, internal DNS and network isolation. I realised that containers do not have to rely on manually assigned IP addresses to discover one another.

**Day 7** brought everything together by introducing me to Docker Hub, image publishing, pulling, tagging and version management. Publishing my own image helped me understand how applications can move beyond a local development environment and become available for deployment elsewhere.

One of the biggest lessons from this challenge is that Docker is more than just a tool for running containers. It provides a way to package applications, manage dependencies, preserve data, connect services and distribute software consistently.

The most challenging part was not necessarily running the commands, but understanding what was happening behind them and troubleshooting when the expected results did not appear.

Moving forward, I would like to explore Docker in greater depth, particularly container security, Docker networking, persistent storage, image optimisation and deploying containerized applications in cloud environments.

This challenge has provided a valuable foundation for my continued learning in cloud computing, infrastructure management and DevOps.

---

[← Back to home]({{ '/' | relative_url }}) · [← Day 6: Docker Networking]({{ '/day06/' | relative_url }})
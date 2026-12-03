---
layout: page
title: "Day 2: Building My First Docker Image"
---

Yesterday I ran someone else's container. Today I built my own: a small webpage packaged into a Docker image and served by Apache. 

## Research

### What is the difference between a Docker image and a container?

A Docker image is a packaged template containing an application, its dependencies and the instructions needed to run it. A container is an instance created from that image, providing an isolated environment where the application runs.

For example, in this challenge, I created a Docker image containing my HTML webpage and an Apache web server. I then used that image to create a running container that served my website

### What is a Dockerfile, and why do we need one?

A Dockerfile is a text file containing instructions that Docker follows when building an image. It specifies the base image, application files and other configurations required to create the environment.

We need it because it makes the image-building process easier, repeatable and consistent without having to configure everything manually each time
### Why can't Docker build an image without a Dockerfile?

In the standard Dockerfile-based build process, Docker needs a Dockerfile to know what steps to follow when creating an image. Without these instructions, it does not know which base image to use, which files to include or how to configure the image.

### What happens if I change my HTML file after building the image?

Changing my original HTML file does not automatically update the image because the COPY instruction adds a snapshot of the file during the image-building process. To include the changes, I need to rebuild the image and create a new container using the updated image.

## What I built

### Step 1: Project folder and webpage

```bash
mkdir Day2 && cd Day2
nano index.html
```

I used mkdir Day2 to create a new directory named Day2 for organizing the files required for my Docker challenge. The cd Day2 command allowed me to navigate into the newly created directory. I then used nano index.html to open the Nano text editor and create an HTML file where I wrote the content of my personal webpage.

I named the file index.html because it is the standard default filename used by web servers such as Apache when serving a website's homepage. When a visitor accesses the website without specifying a particular file, Apache can serve index.html as the default page.


![Day 2 project folder in my terminal]({{ site.baseurl }}/assets/images/creating_index.html.png)

### Step 2: The Dockerfile
Inside the Docker file i added the following code
FROM httpd:2.4
COPY index.html /usr/local/apache2/htdocs/

Inside my Dockerfile, I used the FROM instruction to specify the official Apache HTTP Server image (httpd:2.4) as the base image for my project. This provided an already configured web server environment without requiring me to install Apache manually. I then used the COPY instruction to transfer my index.html file from my local project directory into Apache's document root (/usr/local/apache2/htdocs/). This enabled Apache to locate and serve my webpage when the Docker container was running.

In short,FROM provides the environment, while COPY adds your application files to that environment. Together, they allow you to build a custom Docker image.
### Step 3: Building the image

```bash
docker build -t [container-image] .
```
My image was listed among existing docker images after creation
![My custom image listed by docker images]({{ site.baseurl }}/assets/images/creating_docker_image.png)

### Step 4: Running the container

```bash
docker run -d -p 8080:80 --name [container-name] [your-image-name]
```

-d runs it in the background, -p 8080:80 connects port 8080 on your machine to port 80 inside the container, and --name gives the container a name you choose.

![My container running]({{ site.baseurl }}/assets/images/running_my_docker_container.png)

### Step 5: My website in the browser

![My webpage at localhost:8080]({{ site.baseurl }}/assets/images/docker_website.png)

All verification checks were successful. My custom Docker image was created, the container was running, the ports were correctly mapped, and the HTML file was accessible inside the container. I also confirmed successful deployment by opening http://localhost:8080 in my web browser and viewing my webpage.

## Cleaning up

After confirming that the containers were running well,it was time for cleanup.I first stopped the container then reoved it and lastly removed the image.

![My webpage at localhost:8080]({{ site.baseurl }}/assets/images/docker_cleanup.png)


## Reflection

**What happens if I change my HTML file after building the image?**
Before cleanup I decided to test if the image would change if i edited my file but even after editing and saving it remained the same I had to first stop the existing container,remove it and the run it again inorder to reflect the changes made on my file.

**What I learnt Today**
One of my biggest takeaways was understanding that changes to local application files do not automatically update an already-built image. Images must be rebuilt to include those changes, and a new container must be created to use the updated image.

This challenge helped me understand how Docker can package an application into a portable and reusable environment, making it easier to run consistently across different systems.

[Next: Day 3 →]({{ '/day03/' | relative_url }})
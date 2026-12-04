---
layout: page
title: "Day 6: Docker Networking"
permalink: /day06/
---

For the past few days my containers have talked to each other and I mostly took it for granted. Today I explored how Docker makes this communication possible through networking. Before starting, I expected containers to communicate through their IP addresses, but I wanted to understand how they discover each other by name and how Docker manages communication between different containers.

## Research

Sources I used: [Docker networking docs](https://docs.docker.com/engine/network/)

### What is a Docker network?

A Docker network is a virtual network that allows containers to communicate with one another and, when configured, communicate with external networks.

It provides a way for Docker to manage how containers connect, exchange information and access services. Instead of every container operating independently, Docker networking allows related containers to communicate while keeping unrelated containers separated.

For example, in a web application, a Python application container may need to communicate with a MySQL database container. By placing both containers on the same Docker network, the application can send database requests without exposing the database directly to the outside world.

### The default networks

![docker network ls]({{ site.baseurl }}/assets/images/network_ls.png)

Docker provides three default networks:

**Bridge:** This is the default network used by containers when no other network is specified. It allows containers on the same bridge network to communicate using their IP addresses.

**Host:** This allows a container to share the host machine's network namespace. It removes the normal network isolation between the container and host.

**None:** This disables normal external networking for a container. It is useful when a container does not require network connectivity.

Docker provides different network types because applications have different networking requirements. Some applications need containers to communicate, others need direct access to the host network, while some require network isolation. Having different network types gives developers flexibility and control over container connectivity and security.

## Exploring the default bridge network

I started two Alpine containers without specifying a network. Docker automatically connected both containers to its default bridge network.

Commands used:

```
docker run -d --name container1 alpine sleep 3600
docker run -d --name container2 alpine sleep 3600
```
To find the IP address assigned to the first container, I used:

{% raw %}
```bash
docker inspect container3 --format '{{json .NetworkSettings.Networks}}'
```
{% endraw %}


### Talking by IP address

![Containers communicating by IP address]({{ site.baseurl }}/assets/images/day6_ping_ip.png)

After retrieving the IP address of container1, I used it to test communication from container2.

```
docker exec container2 ping -c 3 <container1-ip>
```

The ping command was successful, meaning that container2 could reach container1 using its IP address.

This demonstrated that containers connected to the same default bridge network can communicate directly using their assigned IP addresses.

### Talking by name

![The failed name test on the default bridge]({{ site.baseurl }}/assets/images/day6_ping_name_fail.png)

Next, I attempted to communicate with the first container using its name.

```
docker exec container2 ping -c 3 container1
```

Unlike the IP address test, this attempt failed because the default bridge network does not provide automatic DNS resolution between containers using their names.

The containers could communicate through their IP addresses because they shared the same network. However, Docker's automatic container-name resolution is not provided on the default bridge network.

This showed me that being connected to the same network does not necessarily mean containers can discover each other by name.

## Creating a custom network

After exploring the default bridge, I created my own bridge network.

```
docker network create --driver bridge my-custom-network
```

To verify that the network had been created, I ran:

```
docker network ls
```

**What driver is being used?**

The network uses the bridge driver. This driver creates a virtual bridge network that allows connected containers to communicate.

**What is the purpose of this network?**

The purpose of the custom network is to provide a separate communication environment for containers that belong to the same application or service.

**How is it different from the default bridge?**

Both networks use the bridge driver, but a user-defined bridge network provides additional features, including automatic DNS resolution between containers using their names or network aliases.

Unlike the default bridge, where containers generally need IP addresses to communicate, a custom bridge allows containers to discover one another by name. It also provides better control over which containers are connected.

## Container-to-container communication on the custom network

![Successful communication by name]({{ site.baseurl }}/assets/images/day6_ping_name_ok.png)

I started two new containers and assigned them to my custom network.

```
docker run -d --name container1 --network my-custom-network alpine sleep 3600
docker run -d --name container2 --network my-custom-network alpine sleep 3600
```
I then tested communication using the first container's name.

```
docker exec container2 ping -c 3 container1
```

The communication was successful.

**Why does container1 work as a hostname this time?**

This works because both containers are connected to a user-defined bridge network. Docker automatically registers container names with its internal DNS service, allowing other containers on the same network to find them by name.

**What role does Docker's internal DNS play?**

Docker's internal DNS service translates container names into their corresponding IP addresses. When container2 tries to reach container1, Docker resolves the name to the correct network IP address.

This makes communication easier because applications can use meaningful names instead of relying on IP addresses that may change when containers are recreated.

## Inspecting the network

![docker network inspect]({{ site.baseurl }}/assets/images/day6_inspect.png)

To understand how Docker had configured my custom network, I ran:

```
docker network inspect my-custom-network
```

The command returned detailed information about the network configuration and the containers connected to it.

Subnet:  172.18.0.0/16.

Gateway: 172.18.0.1

Connected containers: container1 and container2.

Container IP addresses: 172.18.0.3/16 and 172.18.0.2/16

**If a container couldn't reach another one, how would this information help me troubleshoot?**

Inspecting the network would help me establish whether the containers are connected to the same network and whether they have been assigned valid IP addresses.

I could also check the subnet and gateway to understand the network configuration and identify possible connectivity issues. If a container is missing from the connected containers section, it may not have been attached to the network.

This information makes troubleshooting easier because I can identify whether the problem is related to network membership, IP addressing or network configuration instead of assuming that the application itself is faulty.

## Connecting a running container to a network

![A container connected to more than one network]({{ site.baseurl }}/assets/images/day6_multi_network.png)

For this task, I started a third container without specifying a network.

```
docker run -d --name container3 alpine sleep 3600
```

Since I did not specify a network, Docker automatically connected it to the default bridge network.

I then connected the running container to my custom network.

```
docker network connect my-custom-network container3
```

To verify the networks connected to the container, I used:

```
docker inspect container3
```

**How many networks was container3 connected to before and after I connected it?**

Initially, container3 was connected to one network, the default bridge network.

After connecting it to my-custom-network, it was connected to two networks: the default bridge and my custom bridge network.

**What changed when I disconnected it?**

I disconnected the container from the custom network using:

```
docker network disconnect my-custom-network container3
```

After disconnecting it, container3 remained connected to the default bridge network.

This demonstrated that Docker allows a running container to be connected to multiple networks and that network connections can be added or removed without having to recreate the container.

## Network isolation

I created another bridge network to investigate how Docker separates containers.

First, I created the network:

```
docker network create isolated-network
```

I then started a container and connected it to this network:

```
docker run -d --name isolated-container --network isolated-network alpine sleep 3600
```

Next, I attempted to reach the isolated container from container2.

```
docker exec container2 ping -c 3 isolated-container
```

The communication failed because container2 was connected to my-custom-network, while isolated-container was connected to isolated-network.

**Why can't the containers communicate?**

The containers belong to two different user-defined bridge networks. Docker keeps these networks isolated from each other by default, meaning that containers on one network cannot automatically discover or communicate with containers on another network.

**How is network isolation useful when designing an application?**

Network isolation helps separate application components according to their responsibilities and security requirements.

For example, a developer can place frontend services on one network and database services on another, controlling which components can communicate. This reduces unnecessary network access and helps limit exposure of sensitive services.

## Docker Compose networking

Going back to my Python and MySQL application from Day 5:

![My explicit Compose network]({{ site.baseurl }}/assets/images/day6_compose_network.png)

When I first ran my application using:

```
docker compose up
```
Docker Compose automatically created a project-specific default network.

**What network did Compose create?**

Compose created a default bridge network named using the project name followed by _default.

For example, if my project was named python-mysql, the network would be python-mysql_default.

**Which containers joined it?**

Both the Python application container (app) and the MySQL database container (database) joined the project's default network.

**How can my Python app use database as the MySQL hostname?**

Docker Compose makes each service discoverable through its service name on the shared network.

Since my database service is named database, the Python application can use database as its MySQL hostname in its database connection settings.

For example:

```
DB_HOST = "database"
```
Why didn't I need the database container's IP address?

I did not need to specify the database container's IP address because Docker Compose uses Docker's internal DNS service to resolve service names into their corresponding IP addresses.

This is more reliable than hardcoding an IP address because container IP addresses can change when containers are recreated.

**Which Docker commands did I use to check this?**

I used the following commands to investigate the Compose network and its connected containers:

```
docker compose ps
```

To list the available Docker networks:

```
docker network ls
```

To inspect the Compose network and identify its connected containers:

```
docker network inspect <project-name>_default
```

I also used:

```
docker compose config
```

This allowed me to view the resolved Compose configuration.

**What did I change to define the network explicitly, and what is different now?**

Initially, Docker Compose created a default network automatically without requiring me to declare one in the Compose file.

To make the network configuration explicit, I added a network definition to my Compose file and connected both services to it.

My updated configuration followed this structure:

```
services:
  app:
    build: .
    networks:
      - app-network

  database:
    image: mysql:8.0
    networks:
      - app-network

networks:
  app-network:
    driver: bridge
```
With this configuration, both services are explicitly assigned to the same user-defined bridge network.

The main difference is that I now have more control over the network configuration instead of relying entirely on Compose's automatically created default network. The services can still communicate using their service names.

This helped me understand that Docker Compose does more than start multiple containers. It also manages the networking that allows the different services to work together.
## Cleaning up

![Environment after cleaning up]({{ site.baseurl }}/assets/images/day6_cleanup.png)

After completing the practical exercises, I removed the containers and networks I had created to keep my Docker environment clean.

Commands used:

```
docker rm -f container1 container2 container3 isolated-container
```

To remove my custom networks:

```
docker network rm my-custom-network isolated-network
```

To verify the remaining networks:

```
docker network ls
```

I also stopped my Day 5 Compose application and removed its project network when I had finished testing:

```
docker compose down
```

This ensured that the test containers and networks were removed while leaving Docker's default networks intact.

## My answers in my own words

**What is a Docker network?**

A Docker network is a virtual connection that allows containers to communicate with each other and, when configured, access external networks. It helps Docker manage communication between application components while controlling which containers can interact.

**What is the difference between the default bridge and a custom bridge?**

The default bridge is automatically assigned to containers when no other network is specified. Containers connected to it can communicate using IP addresses, but automatic container-name resolution is not supported.

A custom bridge is created by the user and provides additional features, including automatic DNS resolution. Containers can communicate using their names, making it easier to manage applications with multiple services.

**What are the host and none networks?**

The host network allows a container to share the host machine's network namespace instead of having its own separate network stack.

The none network disables normal external networking for a container, providing a more isolated environment.

**Why does name resolution work on custom networks?**

Name resolution works on custom networks because Docker provides an internal DNS service that automatically resolves container names into their IP addresses. This allows containers to communicate using names rather than depending on manually assigned IP addresses.

**How does Docker Compose help containers communicate?**

Docker Compose automatically creates a project-specific network and connects the services defined in the Compose file to it. This allows containers to communicate using their service names.

For example, my Python application can connect to the MySQL database using database as the hostname instead of manually finding and entering the database container's IP address.

**What is network isolation and why is it useful?**

Network isolation is the separation of containers into different networks so that they cannot automatically communicate with one another.

It is useful because it helps control communication between application components, reduces unnecessary access and improves security by limiting which services can interact.

## Reflection

**What surprised me most this week?**
What surprised me most about Day 6 was discovering that containers do not need to know each other's IP addresses to communicate. Docker's internal DNS makes it possible for containers to discover one another using meaningful names.

I also found it interesting that a running container can belong to multiple networks and that Docker Compose automatically handles networking between application services.

Overall, this challenge helped me understand that Docker is not just about packaging and running applications in containers. Networking is also an important part of making containerized applications communicate, work together and remain properly isolated.
---

[← Back to home]({{ '/' | relative_url }}) · [← Day 5: Python, Docker and MySQL]({{ '/day05/' | relative_url }})

[Next: Day 7 →]({{ '/day07/' | relative_url }})
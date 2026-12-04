---
layout: page
title: "Day 5: Python, Docker and MySQL"
permalink: /day05/
---

Yesterday, I learned how Docker Compose can run multiple containers together. Today, I took another step by building my own Python web application, packaging it into a custom Docker image, and connecting it to a MySQL database running in a separate container.

Before starting, I expected the process to involve more configuration than yesterday's challenge because I was no longer just running an existing image. I needed to understand how the application, database, and Docker containers communicate with one another.

## Research

Sources I used: [Flask documentation](https://flask.palletsprojects.com/en/stable/)

### What is Flask?

Flask is a lightweight Python web framework used to build web applications. It provides the tools needed to create web pages, handle requests from users, and return responses through a browser.

For this challenge, Flask is responsible for creating the web application that users access through their browser. It provides the homepage and allows the Python application to retrieve information from the MySQL database and display it.

### What is requirements.txt?

requirements.txt is a file that lists the external Python libraries and their versions or dependencies required by an application.

Instead of installing each library manually, we list the required packages in this file. Docker can then read it and install the dependencies automatically when building the application image.

In this challenge, it contains Flask and mysql-connector-python.

### What is a Dockerfile?

A Dockerfile is a text file containing instructions that Docker follows to build a custom image.

It specifies the starting image, working directory, files to copy, dependencies to install, and the command used to start the application.

For this challenge, I used a Dockerfile to package my Python application and its dependencies into an image that can run inside a container.

### What is the difference between `image:` and `build:`?

**What I thought before I tried it:**  I initially thought both instructions performed the same function because they were both used to specify the image a container would run.

**What I understand now:** 
The two instructions serve different purposes.

image: tells Docker which existing image to use. Docker downloads it from a registry such as Docker Hub if it is not already available locally.

build: tells Docker to create a new image using instructions in a Dockerfile.

## Setting up the project

I started by creating a new project directory and navigating into it.

```bash
cd ~
mkdir Day5 && cd Day5
```
I then created the project files one at a time as I progressed through the challenge.

Each file has a specific responsibility:
**app.py**: Contains the Python application code, including the Flask web server and MySQL connection.
**requirements.txt**: Lists the Python libraries required by the application.
**Dockerfile**: Contains the instructions Docker uses to build the custom Python image.
**docker-compose.yml**: Defines the Python application and MySQL database services, their configurations, networking and storage.

![My Day 5 project folder and files]({{ site.baseurl }}/assets/images/day5_folder.png)

## requirements.txt

I created a file called requirements.txt to specify the Python dependencies needed by my application.
My file contained the following:

```
Flask
mysql-connector-python
```
The two libraries serve different purposes:

**Flask:** Provides the framework for building and running the Python web application.

**mysql-connector-python:** Provides the connection between Python and MySQL, allowing the application to communicate with the database and execute SQL queries.

Keeping dependencies in one file makes it easier to install the same libraries when building the application in different environments.

## The Python application

```
import os
from flask import Flask
import mysql.connector

app = Flask(__name__)


def get_connection():
    return mysql.connector.connect(
        host=os.environ.get("DB_HOST", "database"),
        user=os.environ.get("DB_USER", "root"),
        password=os.environ.get("DB_PASSWORD"),
        database=os.environ.get("DB_NAME"),
    )


@app.route("/")
def home():
    try:
        conn = get_connection()
        cursor = conn.cursor()

        cursor.execute(
            "CREATE TABLE IF NOT EXISTS lessons ("
            "id INT AUTO_INCREMENT PRIMARY KEY, "
            "day INT, topic VARCHAR(100))"
        )
        cursor.execute("SELECT COUNT(*) FROM lessons")
        if cursor.fetchone()[0] == 0:
            cursor.executemany(
                "INSERT INTO lessons (day, topic) VALUES (%s, %s)",
                [
                    (1, "Docker fundamentals"),
                    (2, "Building my first image"),
                    (3, "Docker volumes"),
                    (4, "Docker Compose"),
                    (5, "Python + MySQL with Compose"),
                ],
            )
            conn.commit()

        cursor.execute("SELECT VERSION()")
        version = cursor.fetchone()[0]
        cursor.execute("SELECT day, topic FROM lessons ORDER BY day")
        rows = cursor.fetchall()
        cursor.close()
        conn.close()
    except mysql.connector.Error as err:
        return f"<h1>🐍 Python + Docker + MySQL</h1><p>Could not connect to MySQL: {err}</p>", 500

    items = "".join(f"<li>Day {day}: {topic}</li>" for day, topic in rows)
    return (
        "<h1>🐍 Python + Docker + MySQL</h1>"
        "<h2>Connected to MySQL successfully!</h2>"
        f"<p>MySQL version: {version}</p>"
        f"<ul>{items}</ul>"
    )


if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)

```

What these parts do, in my own words:

- `@app.route("/")`:  This is a Flask route decorator. It tells Flask which function should handle requests made to the homepage of the application. The / represents the root URL.
- `os.environ.get(...)`: This retrieves configuration values from environment variables. In my application, it is used to obtain database connection details such as the hostname, username, password and database name without hardcoding them into the Python code.
- `mysql.connector.connect(...)`: This establishes a connection between the Python application and the MySQL database using the supplied connection details.
- `cursor.execute(...)`: This executes an SQL statement against the connected database. It allows the application to retrieve or manipulate database information.
- `app.run(...)`: This starts the Flask development server and makes the application available on the specified host and port. In Docker, the application needs to listen on 0.0.0.0 so that it can be accessed outside its container.

## The Dockerfile

The Dockerfile contains the instructions for building my custom Python application image.

```
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
EXPOSE 5000
CMD ["python", "app.py"]
```

![My Dockerfile]({{ site.baseurl }}/assets/images/day5_dockerfile.png)

What each instruction does, in my own words:

**FROM:** Specifies the base image that Docker uses to build the new image. In this challenge, it starts with an official Python image, providing the Python environment needed to run the application.

**WORKDIR:** Sets the working directory inside the container. Subsequent commands are executed relative to this directory.

**COPY:** Copies files and directories from the project on my computer into the container's filesystem. For example, it copies the application code and requirements file.

**RUN:** Executes commands during the image-building process. I used it to install the Python dependencies listed in requirements.txt.

**EXPOSE:** Documents the port that the application is expected to listen on inside the container. For this application, the port is 5000.

**CMD:** Specifies the default command Docker executes when a container starts. In this case, it starts the Python Flask application.

## The Compose file

I used the following code for my compose file

```
services:
  app:
    build: .
    ports:
      - "5000:5000"
    environment:
      DB_HOST: database
      DB_USER: root
      DB_PASSWORD: #####
      DB_NAME: day5db
    depends_on:
      - database

  database:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: #####
      MYSQL_DATABASE: day5db
    volumes:
      - db-data:/var/lib/mysql

volumes:
  db-data:
```


![My docker-compose.yml]({{ site.baseurl }}/assets/images/day5_compose_file.png)

## Environment variables

**Where does the Python application get these values?**

The Python application retrieves the values using os.environ.get().

This allows it to read configuration information from the environment in which the container is running.

**Where are they defined in Compose?**

They are defined under the environment section of the Python application service in docker-compose.yml.

Docker Compose passes these values into the application container when it starts.

**Why is database used as the hostname?**

database is the name of the MySQL service defined in the Compose file.

Docker Compose provides an internal DNS system that allows containers on the same Compose network to find each other using their service names.

Therefore, the Python application can use database as its hostname instead of an IP address.

**Why don't I need the database container's IP address?**

Docker automatically handles service discovery and name resolution within the Compose network.

Instead of manually finding and configuring the database container's IP address, I can use its service name. This is more convenient because container IP addresses can change when containers are recreated, while the service name remains consistent.

**Giving the database a permanent home**

Databases contain information that needs to remain available even when containers are stopped or removed.

To achieve this, Docker provides volumes, which allow data to exist independently of a container's lifecycle.


## Giving the database a permanent home

**What is a named volume?**

A named volume is a storage area managed by Docker that can be attached to one or more containers.

Unlike files stored only inside a container, the data in a named volume can remain available even after the container using it is removed.

**Where does MySQL store its data?**

The official MySQL Docker image stores its database files in:

```
/var/lib/mysql
```

This is the location where MySQL keeps its database information inside the container.

**Why is a named volume useful for databases?**

A named volume helps protect database information from being lost when a container is stopped, removed or recreated.

It allows the database container to be replaced without necessarily losing the information stored in the database.

**What happens to my database when the container is removed?**
I added a new row to test if I remove a container it will disappear .

I tested what happens to the database when its container is removed. I then recreated the container and checked whether the previously stored database information was still available.


**./:/app compared with db-data:/var/lib/mysql**

These two configurations are different types of Docker storage mounts.

**./:/app**

This is a bind mount. It maps the current project directory on my computer to /app inside the container.

It allows files on my computer to be accessed and modified from inside the container.

**db-data:/var/lib/mysql**

This is a named volume. It maps a Docker-managed storage volume called db-data to MySQL's data directory.

It allows database information to persist independently of the database container.

The main difference is that a bind mount connects a container to a specific location on the host machine, while a named volume is managed by Docker.

## Building and starting everything

**My predictions before running `docker compose up -d --build`:**

- How many containers? Two containers: one for the Python application and another for MySQL.
- Which image will Docker build? A custom image for my Python application using the Dockerfile.
- Which image will Docker download? The official MySQL image, assuming it is not already available locally.
- What network will be created? A default Docker Compose network to allow the two services to communicate.
- What volume will be created? A named volume called db-data for persistent MySQL storage

![My custom Python image being built]({{ site.baseurl }}/assets/images/day5_build.png)

**What actually happened:** The expected result was two running containers, a custom  build Python image, an official MySQL image, a Compose network with the name day5_default and a named volume.

![Both containers running]({{ site.baseurl }}/assets/images/day5_containers_running.png)

## My application in the browser
After starting the containers, I opened my browser and navigated to:
http://localhost:5000

The expected application output was:

Python + Docker + MySQL

Connected to MySQL successfully!

The application demonstrated that the Flask web server was running and that it could communicate with the MySQL database to retrieve information.

![My Python application connected to MySQL]({{ site.baseurl }}/assets/images/day5_browser.png)



## How the containers talk to each other
The Python application and MySQL database run in separate containers, but Docker Compose connects them through a shared network.

![Network details]({{ site.baseurl }}/assets/images/day5_network.png)

**What network are they using?**

They use the default network automatically created by Docker Compose for the project.

The network allows the services to communicate with one another.

**What is the MySQL service name?**

The MySQL service name is database, as defined in my docker-compose.yml file.

**How does Python find MySQL?**

The Python application uses the DB_HOST environment variable to obtain the hostname.

The value is set to database, which Docker resolves to the correct MySQL container.

**Why can it use database instead of an IP address?**

Docker Compose provides automatic DNS-based service discovery.

This means Docker resolves the service name to the appropriate container IP address internally. I do not have to manually configure or track the IP address.

**Which Docker commands did I use to check this?**

```
docker compose ps
```

Displays the services and their container status.

```
docker network ls
```

Lists the Docker networks available on my machine.

```
docker network inspect <network-name>
```
Displays detailed information about a particular network, including the containers connected to it.

```
docker compose logs
```

Displays logs from the Compose services, which can help investigate communication or application errors.

## Cleaning up

![Environment after cleaning up]({{ site.baseurl }}/assets/images/day5_cleanup.png)

**What is the difference between `docker compose stop` and `docker compose down`?**
 Although both commands stop the running services, they perform different cleanup operations.

**docker compose stop**

Stops the running containers without removing them.

The containers remain available and can be started again using:

```
docker compose start
```

**docker compose down**
Stops and removes the containers and the default Compose network.

However, named volumes are not removed by default. This means the MySQL data stored in the named volume remains available when the services are recreated.

To remove named volumes as well, Docker Compose provides:

```
docker compose down -v
```

The -v option removes the Compose project's named volumes, so it should be used carefully when the database contains information that needs to be preserved.

## Reflection

**What surprised me most today?**

What surprised me most was how easily two separate containers could communicate and work together to provide a functioning application.

I initially thought that connecting a Python application to a database running in another container would require manually configuring IP addresses and additional networking settings. However, Docker Compose's service discovery made the process much simpler.

I also learned that Docker volumes are important because application containers and persistent database storage do not have to share the same lifecycle.

**Which part was the most difficult?**
The most challenging part was understanding how the different components worked together, particularly the connection between the Python application and the MySQL database.

I had to understand how environment variables supplied database configuration, how Docker Compose networking allowed services to communicate, and why the database service name could be used instead of an IP address.

This challenge helped me understand that containerization is not just about running applications in isolated environments. It is also about connecting those environments and managing the resources they depend on.

---

[← Back to home]({{ '/' | relative_url }}) · [← Day 4: Docker Compose]({{ '/day04/' | relative_url }})
[Next: Day 6 →]({{ '/day06/' | relative_url }})
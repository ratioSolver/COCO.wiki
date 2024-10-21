# Windows

To get started on Windows, install the Windows Subsystem for Linux ([WSL](https://learn.microsoft.com/en-us/windows/wsl/install)). Open a command prompt and run the following command:

```bash
wsl --install
```
Follow the on-screen instructions to complete the installation process.

# Windows & Linux

Next, you will need to install [Docker Desktop](https://www.docker.com/products/docker-desktop/). Simply download and install Docker, and follow the steps provided during the installation process.

# Cloning the Repository

Once Docker is installed, clone the repository from GitHub, including all submodules, by running the following command in your terminal:

```bash
git clone -b memory --recursive https://github.com/ratioSolver/cocoGUI
```

This will download the source code along with any required submodules for the project.

# Creating the Compose File

To set up the environment for your application, create a compose.yaml file in the same directory where you cloned the repository. This file will contain configuration details to create a multi-container application. Here's a sample configuration for the CoCo application:

```yaml
services:
  coco-db:
    container_name: coco-db
    image: mongo
    restart: always
    networks:
      - coco-net

  coco:
    container_name: coco
    build: <coco-folder>
    ports:
      - "8080:8080"
    networks:
      - coco-net
    depends_on:
      - coco-db
    restart: always
    environment:
      - MONGODB_HOST=coco-db

networks:
  coco-net:
```

This file defines two services: one for the [MongoDB](https://www.mongodb.com) database and another for the CoCo application server. The two services are connected via a custom network called `coco-net`.

# Running the Application

Once the configuration file is ready, navigate to the directory where the `compose.yaml` file is located and run the following command:

```bash
docker compose up
```

Docker will automatically download the MongoDB image and build the CoCo server from the source code. It will then create and start two containers: coco-db and coco.

You can verify that the application is running successfully by visiting:

```bash
http://localhost:8080
```

If everything is set up correctly, you should be able to interact with the CoCo server through your browser.

# System Configuration

The `compose.yaml` file maps port `8080` on the CoCo server to port `8080` on the host machine. If port `8080` is already in use on your host machine, or if you'd prefer to expose the service on a different port, you can easily modify the service configuration in the `compose.yaml` file.

To do this, update the coco service configuration by changing the `8080:8080` mapping to `<desired-port>:8080`, where `<desired-port>` is the new port number you want to use on your host machine.

For example, if you want to use port 9090 on the host machine, you would modify the configuration like this:

```yaml
ports:
  - "9090:8080"
```

After making this change, the CoCo server will be accessible on `http://localhost:9090` instead of `http://localhost:8080`.

Make sure to restart your Docker containers for the changes to take effect:

```bash
docker compose down
docker compose up
```

This will ensure that the updated port mapping is applied correctly.


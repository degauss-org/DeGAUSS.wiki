## Install Docker

#### Linux

If using Linux, install Docker on your machine following the instructions [here](https://www.docker.com/products/overview#/install_the_platform).

#### Windows or macOS

If using Windows or macOS, download and install [Docker Toolbox](https://www.docker.com/products/docker-toolbox).

*Note: Docker is natively supported on most linux distributions, but requires Microsoft Windows 10 Professional or Enterprise 64-bit if you are using Windows and Apple macOS Yosemite 10.10.3 or or above if you are using Apple.  All of the DeGAUSS images should run without problems on the native version of Docker and on Docker Toolbox; however, we recommend using Docker Toolbox to minimize issues and potential problems if you are not familiar with the command line or using docker in general.*

#### Troubleshooting Common Installation Problems

- If you are trying to install on Windows and receive the error message `docker computer does not have VT-X/AMD-v enabled, enabling it in BIOS is mandatory` when trying to startup the virtual box / Docker Quickstart Terminal, then you need to boot into your computer's BIOS settings and enable VT-X. If you are unsure how to boot into your BIOS settings try rebooting your computer and hold down F2 while it restarts.  It should look something like [this](https://goo.gl/images/rPbKVd) but will be different depending on the exact make and model of your computer.
- Do not attempt to use Docker Toolbox when connected to a virtual network (i.e. remoting in to a work machine from home) or when using a proxy.  Docker Toolbox works by communicating with a virtual machine and these settings will cause problems.

## Using Docker

To test your installation, open the Docker Quickstart Terminal Application (or a shell if using Linux).  This is usually installed to your Applications or Programs folder and there is also often a shortcut created on the Desktop. 

Run `docker run hello-world` and you should see some output describing what Docker did and that it is working correctly.

Notice that after asking Docker to run a container, if it does not find the image locally, it downloads it from an online repository. This is only necessary the first time you run a container from each image.  Once downloaded, Docker will continue to use the same local image to create containers. 
Installation instructions:

The instructions assume that there is an existing Docker installation in your system (for instructions on this please refer to the official Docker documentation), including Docker Swarm (ver. 1.13 and above).

# Acquisition of 3ALib jar files

The latest version of the 3ALib jar executables (including the source code) can be found at:
https://github.com/cloudperfect-project/CloudPerfect/tree/master/3ALib/Executable

Each jar file needs to be copied locally and be available for the next phase, which is the creation of the two different Docker Images.
One for the Auditoring process and the other for the SLA Calculation process.


# Docker Image Creation

## Auditor Image

For the Auditor Docker Image Creation phase, one needs to start from the baseline Java image to speed up the process. First create a directory with the local 3alib Auditor jar file (along with configuration files) and the Dockerfile. The content of the needed Dockerfile is:

FROM library/open-jdk:latest
COPY . /3alib/
WORKDIR /3alib
CMD ["ls"}

For building the respective image, the following command needs to be used:
docker build -t 3alib .


## Calculator Image 

For the Calculator Docker Image Creation phase, one needs to start from the baseline Java image to speed up the process. First create a directory with the  3alib Calculator jar file and the Dockerfile.In the Dockerfile we set the local timezone of the Image with this command (needed for the calculation process) "echo "Europe/Athens" > /etc/timezone make sure to adapt this timezone to your region.The content of the needed Dockerfile is:

FROM library/openjdk:latest
RUN echo "Europe/Athens" > /etc/timezone
RUN rm /etc/localtime
RUN dpkg-reconfigure -f noninteractive tzdata
COPY . /3alib
WORKDIR /3alib
CMD ls

For building the respective image, the following command needs to be used:
docker build -t 3alib-calculator .







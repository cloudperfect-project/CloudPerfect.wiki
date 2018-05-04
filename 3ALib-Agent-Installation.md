Installation instructions:

The instructions assume that there is an existing Docker installation in your system (for instructions on this please refer to the official Docker documentation), including Docker Swarm (ver. 1.13 and above).

# Acquisition of 3ALib jar file
The latest version of the 3ALib jar executable (including the source code) can be found at:
https://github.com/cloudperfect-project/CloudPerfect/tree/master/3ALib/Executable

The jar file needs to be copied locally and be available for the next phase, which is the Docker Image Creation

# Docker Image Creation

For the Docker Image Creation phase, one needs to start from the baseline Java image to speed up the process. Then the local 3alib jar file needs to be in a subdirectory (named 3alib) of the directory where the Dockerfile needed for the image creation resides. The content of the needed Dockerfile is:

FROM library/open-jdk:latest
COPY ./3alib /
CMD ["ls"}

For building the respective image, the following command needs to be used:
docker build -t 3alib -f Dockerfile







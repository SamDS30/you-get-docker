You-Get Docker Environment

This repository contains a Dockerfile to run and test the you-get project in 
an isolated environment.

Requirements

1.Docker installed locally

2.Git

Build the Docker image:
docker build -t you-get-env .

Run container:
docker run -it you-get-env bash

Inside the container, Python and dependencies are available for testing the project.

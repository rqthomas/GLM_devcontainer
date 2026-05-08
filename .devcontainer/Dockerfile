FROM rocker/tidyverse:latest

RUN apt-get update -y && \
    apt-get install -y \
        libnetcdf-dev \
        libgd3 \
        libgd-dev \
        gfortran \
        devscripts \
        debhelper && \
    rm -rf /var/lib/apt/lists/*

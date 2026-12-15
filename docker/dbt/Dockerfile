#dibangun diatas python 3.11 (base image)
FROM python:3.11-slim

# install git, karena dibutuhkan oleh dbt-debug (u/ mengecek kesiapan environment) dan dbt deps
RUN apt-get update \ 
    && apt-get install -y --no-install-recomends git \
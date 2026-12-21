This repo is a fork of the official Odoo Docker repository.
    This fork allows for easy customization of the Odoo Docker image by adding additional Python dependencies.
    This allows developers to easily extend the functionality of Odoo by including additional Python packages in the Docker image like pandas, matplotlib, and others.
    Inside the folder 18.0 you will find the Dockerfile customized with additional Python dependencies and config file location
    When the main repo changes, you may need to update your fork and adjust your customizations accordingly.
------------------------------
Purpose
    In order to add python dependencies (like pandas and matplotlib) to odoo dockerized installation / image.

Steps
    You need to create a custom image:
    download dockerfile and other files needed from the odoo docker github repo
    place them in the src directory
    Go to the dockerfile in src directory and add (in the section: # Install some deps, lessc and less-plugin-clean-css, and wkhtmltopdf) the dependencies in the form python3-DEPENDENCY replace DEPENDNCY with the name of the pakage
    Go to compose .yaml and rename the service (if needed) odoo_custom_by_odaher to something else but keep its parameters the same
    Go to compose .yaml and change the ports for odoo and pgadmin
    From within the compose file directory in wsl >docker compose up -d (this will build the image and name it whatever you chose, and then fire up the containers, odoo will be at: localhost:PORT_YOU_CHOSE)

Hostinger image transfer
    If you want to transfewr the new customized image to a server you can save the image to tar file and then run compose with the tar file:
    If you have a Docker image saved as a .tar file (exported with docker save) and you want to use it in a docker-compose.yml, Docker Compose itself cannot directly load an image from a file — it can only reference images that are already available locally or on a registry.
    The correct workflow is:

    1. Save and Load the Image
        If you already have the image file:
        Bash# Save an image to a file (example)
        docker save myimage:latest -o myimage.tar

        # Load it on the target machine
        docker load -i myimage.tar

        After docker load, the image will be available locally with its original name and tag.

    2. Reference It in docker-compose.yml
        Once the image is loaded locally, you can use it like any other image:
        Yamlversion: "3.9"
        services:
        app:
            image: myimage:latest
            container_name: my_app
            ports:
            - "8080:80"

        When you run:
        Bashdocker compose up

        Compose will use the local image without pulling from a registry.

    3. Automating Load + Compose
        If you want to make it a single step, you can wrap it in a script:
        Bash#!/bin/bash
        set -e

        # Load the image from file
        docker load -i ./myimage.tar

        # Start the services
        docker compose up -d

    4. Alternative: Build from a Local Dockerfile
        If you have the Dockerfile instead of a .tar:
        Yamlversion: "3.9"
        services:
        app:
            build:
            context: .
            dockerfile: Dockerfile


    ✅ Key Point:
        docker-compose.yml cannot directly point to a .tar file — you must docker load it first so that Compose can reference it by name.
        If you want, I can give you a Compose file that automatically loads the .tar image using an init container so you don’t need a separate script. Would you like me to prepare that?
    






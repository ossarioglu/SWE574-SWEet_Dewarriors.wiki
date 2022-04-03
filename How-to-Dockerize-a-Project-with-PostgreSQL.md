# Installations

First of all install Docker Destop on your PC. You can find relevant version for your operating system from [here](https://www.docker.com/products/docker-desktop/).

# Creating Docker Files:

You need 3 files to containerize your project.
* **requirements.txt** : This file contains installation requirements of your project. This enables standardization of installing packages for all containers. Example below has 3 installation requirements:      
` Django>=3.0,<4.0`         
` psycopg2>=2.8`        
` Pillow==8.4.0`      

* **Dockerfile** : This file has no extension. It specifies environment to install the application.
   * FROM: Installation package that includes pre-defined image environment of Dockers
   * ENV PYTHONUNBUFFERED: This allows for log messages to be immediately dumped to the stream instead of being buffered
   * WORKDIR: This defines where your app will be installed in the image
   * COPY: Copy your local code to image
   * RUN: This runs command line at image

   Below is a sample file:

   ` FROM python:3`    
   ` ENV PYTHONUNBUFFERED = 1`      
   ` WORKDIR /usr/src/app`     
   ` COPY . .`     
   ` RUN pip install -r requirements.txt`     

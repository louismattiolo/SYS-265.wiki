## Introduction 
[Monica](https://www.monicahq.com/) is an open-source personal relationship management (PRM) system designed to help individuals keep track of their personal and social relationships.

Here is the official docker image for it https://hub.docker.com/_/monica 


***
## Prerequisites:

A machine that is able to pull docker images from the web


***
## Installing 

Step 1.  Curl these 2 files 

`` curl -sSL https://raw.githubusercontent.com/monicahq/docker/main/.examples/full/web/nginx.conf -o web/nginx.conf ``

`` curl -sSL https://raw.githubusercontent.com/monicahq/docker/main/.examples/full/web/Dockerfile -o web/Dockerfile ``

Step 2. Edit your docker-compose.yml file and replace it with my docker-compose configuration. [docker-compose.yml](https://github.com/louismattiolo/SYS-Admin-2/blob/main/docker-compose.yml)

Step 3. Now run ``docker-compose up -d`` and ``docker ps`` to check if the program has started.

Step 4. MAKE SURE TO CREATE YOUR ACCOUNT ON MONICA BEFORE YOU CONTINUE  (You should be able to connect by going to docker01-yourname:8085

Step 5. Run this command ``docker-compose exec app php artisan setup:production``

Step 6. That's it! Monica is all set up and ready to be used!
![image](https://github.com/user-attachments/assets/344306a8-1078-4efe-a1f6-7927f54a789c)


***



Docker commands
-------------------
docker --version (check version)
docker login (to login to docker)
docker info
docker build -t guessing-game:v1 . (create docker image to the application place where Dockerfile is present . represents current)
docker images (to see all available images)
docker ps -a (to see what are all running)

docker run -d -p 8080:80 --name guessing-game guessing-game:v1
-d (detached mode)
-p 8080:80 (map host port 8080 to container port 80)
-name guessing-game (give container a name)
guessing-game:v1 (use our image)

docker ps (shows the running containers)

docker stop guessing-game (stop the guessing-game container)

docker start guessing-game (start the guessing-game container)

docker restart guessing-game (restart container )

docker logs guessing-game (View container logs)

docker exec -it guessing-game sh (it lets to enter the running container and expore its running environment)
In this environment :
    cd /usr/share/nginx/html
    ls

------------------------To push the local created image into docker.com------
docker login

docker tag guessing-game:v1 vaahne/guessing-game:v1 (tag your image)
docker push vaahne/guessing-game:v1 (pushs to the docker hub)

Command	        Purpose
=====================================
docker build =>	Create image locally
docker run	 => Create and start container
docker exec	 => Enter running container
docker tag	 => Assign repository name/tag
docker push	 => Upload image to Docker Hub
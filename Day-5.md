Go to docker hub & login

docker pull hello-world docker images docker run hello-world

Search "busybox" in Docker Hub

docker pull busybox:1.32.0 docker images docker run busybox:latest

docker pull elmsln/haxcms docker run -p 80:80 elmsln/haxcms

Username: admin

Day 4 After creating Swarm:

docker network create --driver overlay vote

docker network ls

docker node ls

docker service create --network vote --name voteapp --replicas 6 -p 8080:80 docker/example-voting-app-vote

docker service ls

docker service ps voteapp

docker run --name supergrok -d jpetazzo/supergrok

docker logs supergrok

docker service create --name redis --network vote redis

docker service ls Password: nBVgVvnQguoh

docker network create --driver overlayer vote

docker network ls

docker node ls

docker service create --network vote --name voteapp --replicas 6 -p 8080:80 docker/example-voting-app-vote

docker service ls

docker service ps voteapp

Loginto Ngrok

docker run --name supergrok -d jpetazzo/supergrok

docker logs supergrok

docker run --net host -ti jpetazzo/ngrok https 10.0.3.5:8000

docker service create --name redis --network vote redis

docker service ls

docker run --net host -ti jpetazzo/ngrok https 10.0.3.3:8000

Node 2* last ngrok

cat < ngrok.yml Authtoken: YOUR_NGROK_AUTHTOKEN tunnels: myapp: proto: http addr: 192.168.0.65:8000 EOF
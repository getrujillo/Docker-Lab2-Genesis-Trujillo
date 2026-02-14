
docker build -t nextjs-docker-app .
docker images
docker run -p 3001:3000 nextjs-docker-app
http://localhost:3001

docker-build.png 
docker-images.png 
app-running.png 


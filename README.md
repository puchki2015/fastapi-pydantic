### How to deploy docker image###
1. Open Docker Desktop from your machine
2. docker build -t puchki2015/insurance-premium-api .
3. Login to docker hub
4. Push image to Dockerhub docker push puchki2015/insurance-premium-api
5. Run docker image locally 
     docker run -d -p 8000:8000 puchki2015/insurance-premium-api

 6. Access the API through localhost:8000    
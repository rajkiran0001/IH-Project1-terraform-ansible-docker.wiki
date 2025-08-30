# *Project UI*
1. vote send request to redis (in memory db that queues all the votes 1000/2000.
2. worker listens to redis every 5 secs or even lesser and updates the db
3. result get the value of the votes from the db  

# *Start the project:*
* first run the project locally, create the images, containerize them 
* you need to configure $ nano ~/.ssh/config
```
<img width="618" height="407" alt="image" src="https://github.com/user-attachments/assets/99dadef1-b38f-4545-ab92-bd1f9d2bd2a2" />
````
* you can do ssh backend - to ssh into backend \
Run through Git CI/CD Pipeline: \
1. you change the code in env/prod or env/dev and push it to main branch. Git will automatically start the pipeline - Go to github repo and see in github Actions
2. You can also rerun the action in the github repository - go to actions on top right - rerun jobs
Run locally:
1. cd terraform
2.  terraform validate (To validate the code)
3.  terraform plan (To see the plan what is going to happen in the aws when you apply)
4.  terraform apply (Go to apply in the aws in real time) The files outside the module (main.tf, provider.tf) are globlly available
5. cd ansible 
6.  ansible-playbook -i inventory.ini deploy_app.yml
7. Go to aws public instance(vote+result app and run http://<ip-address>:8080 (vote app) http://<ip-address>:8080 (resultapp) 
8. create lock file based on the file backend.tf (add LockId as partitionKey)
9. state file is automatically created in S3 based on the file backend.tf
# *What to know in terraform:*
1. in the global main.tf file, the data is received from the module's output file and then sent them to the modules through variable declaration
2. first always do terraform plan and check what modification terraform is going to do in the aws
3. git actions CI/CD pipeline that takes the project automaticaly from the main branch and deploy it.
# *What to know in ansible:*
1. It runs the play, task - make sure the images are in docker hub
2. always put db first, then backend and then frontend. 
3. you need to remove the container when you want to run the ansible playbook again and again. if remove is already return in the playbook then no need to remove manually
# *what to know in env folder*
1. prod and dev - totally both creates 6 instances - 3 for dev and 3 for prod - you can change the config to work with either prod or dev and merge accordingly
# Where difficulties would come
1. security groups of workers, redis, db
2. port mappings (8080:80)
3. you need to ssh into the instance and do docker logs <container name> and see why it is not running
# Useful commands
docker exec -it  <posgres -container id> bash \
psql -U postgres  (to go inside postgres) \
postgres=# SELECT * FROM votes;" \	
docker ps | grep redis
0.0.0.0:6379->6379/tcp 
docker run -d --name redis -p 6379:6379 redis \
redis-cli -h localhost ping \
Pong
ansible all -i inventory.ini -m ping (to ping all the servers for checking connections) \
ssh -vvv public (shows each step) \
Others
# Normal Docker: here the worker, redis and db are in backend network, vote and result are in both frontend and backend network -> worker can communicate to redis and db throung the DB_HOST name because they are in same network
```version: '3.8'

services:
  vote:
    build: 
      context: ./vote
      target: dev
    depends_on:
      redis:
        condition: service_healthy
    healthcheck: 
      test: ["CMD", "curl", "-f", "http://localhost"]
      interval: 15s
      timeout: 5s
      retries: 3
      start_period: 10s
    volumes:
      - ./vote:/usr/local/app
    ports:
      - "8080:80"
    networks:
      - front-tier
      - back-tier

  result:
    build: ./result
    entrypoint: nodemon --inspect=0.0.0.0 server.js
    depends_on:
      db:
        condition: service_healthy 
    volumes:
      - ./result:/usr/local/app
    ports:
      - "8081:80"
      - "127.0.0.1:9229:9229"
    networks:
      - front-tier
      - back-tier

  worker:
    build: 
      context: ./worker
      dockerfile: Dockerfile
    depends_on:
      redis:
        condition: service_healthy 
      db:
        condition: service_healthy 
    environment:
      - DB_HOST=db
      - DB_USERNAME=postgres
      - DB_PASSWORD=postgres
      - DB_NAME=postgres
      - REDIS_HOST=redis
    networks:
      - back-tier


  redis:
    image: redis:alpine
    volumes:
      - "./healthchecks:/healthchecks"
    healthcheck:
      test: ["CMD", "redis-cli", "PING"]
      interval: "5s"
      timeout: "5s"
      retries: 3
    networks:
      - back-tier

  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: "postgres"
      POSTGRES_PASSWORD: "postgres"
    volumes:
      - "db-data:/var/lib/postgresql/data"
      - "./healthchecks:/healthchecks"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: "5s"
      timeout: "5s"
      retries: 5
    networks:
      - back-tier

volumes:
  db-data:

networks:
  front-tier:
  back-tier:
```
# Ansible
here the worker, redis in one private instance and db is in another private instance and, vote and result are in public instance and bastion needs to ssh into all of them so port is exposed-> worker can communicate to redis and db throung the DB_HOST name because they are in same network
 ``` - name: Run redis container
      docker_container:
        name: redis
        image: redis
        ports:
          - "6379:6379"
        env:
          PG_HOST: "10.0.2.95" 
          PG_PORT: "5432" 
          PG_USER: "postgres" 
          PG_PASSWORD: "postgres" 
          PG_DATABASE: "postgres"        
        state: started
        restart_policy: always

    - name: Run worker container
      docker_container:
        name: worker
        image: rajdoc111/raj-two-worker:latest
        env:
          REDIS_HOST: "10.0.2.121"
          REDIS_PORT: "6379"
          DB_HOST: "10.0.2.95"
          DB_PORT: "5432"
          DB_USERNAME: "postgres"
          DB_PASSWORD: "postgres"
          DB_NAME: "postgres"
        state: started
        restart_policy: always     
```

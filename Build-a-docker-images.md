# Use docker compose
`docker-compose -f "docker-compose.yml" up -d --build`

# Or build images separately
``` bash
# build application image
docker build --rm -f "Dockerfile" -t timesheet:latest .

# build DB image
sudo docker run --name pg-docker -e POSTGRES_USER=timesheet -e POSTGRES_PASSWORD=timesheet -e POSTGRES_DB=timesheet -d -p 5432:5432 postgres

# # build DB image - alternatively Mount $HOME/docker/volumes/postgres on the host machine to the container side volume path /var/lib/postgresql/data created inside the container. This ensures that postgres data persists even after the container is removed.
sudo docker run --name pg-docker -e POSTGRES_USER=timesheet -e POSTGRES_PASSWORD=timesheet -e POSTGRES_DB=timesheet -d -p 5432:5432 -v $HOME/docker/volumes/postgres:/var/lib/postgresql/data  postgres
```

# Save and Import images on another machine
``` bash
# save images
docker save -o ./postgres.tar postgres:latest
docker save -o ./server.tar timesheet_server:latest
# copy to target machine
# load images
docker load -i <path to image tar file>
```
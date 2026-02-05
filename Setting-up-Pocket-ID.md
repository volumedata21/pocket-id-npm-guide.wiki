## Docker Compose
Docker compose for Pocket-ID living on a docker network named 'dockernet':

```
services:
  pocket-id:
    container_name: pocket-id
    image: ghcr.io/pocket-id/pocket-id:v2
    restart: unless-stopped
    env_file: .env
    ports:
      - 1411:1411
    volumes:
      - "./data:/app/data"
    # Optional healthcheck
    healthcheck:
      test: [ "CMD", "/app/pocket-id", "healthcheck" ]
      interval: 1m30s
      timeout: 5s
      retries: 2
      start_period: 10s
  networks:
  default:
    name: dockernet
    external: true
```

## Docker Networks
To create a docker network run the command ```docker network create [network name]```. For example, to create a docker network named 'dockernet' run ```docker network create dockernet```. You can see your existing networks by typing in ```docker network ls```, and see what apps are running on each network ```docker network inspect [network]```.

The reason to use docker networks is it makes it easier for containers to talk with each other. 

## Recap

1. Pocket ID should now be available on port 1411 of the host device.
2. We'll want Pocket ID, Nginx Proxy Manager, and our OAuth proxy to live on the same docker network (possibly not necessary)
3. You can name your docker network anything you want.


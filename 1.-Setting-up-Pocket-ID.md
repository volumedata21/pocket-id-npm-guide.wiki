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

## .env file
```
See the documentation for more information: https://pocket-id.org/docs/configuration/environment-variables

# These variables must be configured for your deployment:
APP_URL=https://auth.example.com

# Encryption key (choose one method):
# Method 1: Direct key (simple but less secure)
# Generate with: openssl rand -base64 32
ENCRYPTION_KEY=USE COMMAND ABOVE TO GENERATE
# Method 2: File-based key (recommended)
# Put the base64 key in a file and point to it here.
# ENCRYPTION_KEY_FILE=/path/to/encryption_key

# These variables are optional but recommended to review:
TRUST_PROXY=false
MAXMIND_LICENSE_KEY=
PUID=1000
PGID=1000
```

* Replace ```APP_URL=https://auth.example.com``` with your Pocket ID URL. I believe this must be an HTTPS address, so now would be a good time to create an entry in Nginx Proxy Manager for Pocket ID and add it here. 

* Replace ```ENCRYPTION_KEY=USE COMMAND ABOVE TO GENERATE``` by using the command ```openssl rand -base64 32```. For example:  ```ENCRYPTION_KEY=rh3NzcaWplICUDiQ0rt8voIfdDwPyFN3S4skAz8b/Ik=```

## Docker Networks
To create a docker network run the command ```docker network create [network name]```. For example, to create a docker network named 'dockernet' run ```docker network create dockernet```. You can see your existing networks by typing in ```docker network ls```, and see what apps are running on each network ```docker network inspect [network]```.

The reason to use docker networks is it makes it easier for containers to talk with each other. 

## Recap

1. Pocket ID should now be available on port 1411 of the host device.
2. We'll want Pocket ID, Nginx Proxy Manager, and our OAuth proxy to live on the same docker network (possibly not necessary)
3. You can name your docker network anything you want.


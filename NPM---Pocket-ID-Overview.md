# What is this?
Pocket ID let's you secure your self-hosted apps via OIDC. Let's say you have 10 apps and you want them secured, and they all have domain names pointed to them via Nginx Proxy Manager (eg pdf.example.com, photos.example.com, music.example.com, etc). With Pocket ID you can set this up so if you go to any of these URLs you'll be prompted to log into Pocket ID. Once you're logged in to Pocket ID, you'll be logged into all of your services and you won't have to log into any of them. Boom!

### What you're launching
You'll need to run one instance of Pocket ID and at least one instance of Oauth2. These are both run as Docker containers. You'll launch additional Oauth2 containers if you have multiple domain names you'd like use behind Pocket ID. For example, you might own example1.com and example2.com, using example1.com for services only accessible on your LAN and example2.com for services accessible via the internets. 

### The Quick Rundown
I'm assuming you already have a running instance of Nginx Proxy Manager. 

1. First grab the docker compose file for Pocket ID, then the .env file, put them in the same folder, then change anything needed. At the very least you're editing that .env file. 

2. Then you'll have to create another compose file (or you can keep Oauth2 in the same compose file as your pocket-id instance), fill out all of the proper Oauth2 variables, and then launch your Oauth2 container. 


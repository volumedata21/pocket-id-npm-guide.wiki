## Docker compose for Oauth2

```
oauth2-proxy:
    image: quay.io/oauth2-proxy/oauth2-proxy:latest
    container_name: oauth2-proxy-example1
    restart: unless-stopped
    environment:
      OAUTH2_PROXY_HTTP_ADDRESS: '0.0.0.0:4180'
      # Generate a secure cookie secret (e.g. `openssl rand -base64 24`)
      OAUTH2_PROXY_COOKIE_SECRET: 'SECURE KEY'
      OAUTH2_PROXY_COOKIE_DOMAINS: '.example1.com' # <-- URL you want to use
      OAUTH2_PROXY_WHITELIST_DOMAINS: '.example1.com' # <-- URL you want to use

      # Provider Config
      OAUTH2_PROXY_PROVIDER: 'oidc'
      OAUTH2_PROXY_CLIENT_ID: 'GENERATED IN POCKET ID' # We will set this in Step 2
      OAUTH2_PROXY_CLIENT_SECRET: 'GENERATED IN POCKET ID' # We will get this in Step 2
      OAUTH2_PROXY_OIDC_ISSUER_URL: 'https://auth.example1.com' # # <-- Your Pocket ID URL

      # Redirect Config
      OAUTH2_PROXY_REDIRECT_URL: 'https://auth.example1.com/oauth2/callback' # <-- Replace auth.example1.com part with URL you want to use
      OAUTH2_PROXY_EMAIL_DOMAINS: '*'

      # Optional: Pocket ID specific tweaks
      OAUTH2_PROXY_SCOPE: 'openid profile email groups'
    extra_hosts:
      # CRITICAL: oauth2-proxy needs to resolve auth.example.com to reach Pocket ID.
      # Mapping this to your host IP ensures the request hits NPM (port 443)
      # and loops back correctly to Pocket ID with valid SSL.
      - "auth.example1.com:[host-ip]" # <-- Replace with pocket-ID URL and host's IP address

# ADD LINES BELOW IF IN THE SAME COMPOSE AS POCKET ID
#    depends_on:
#      - pocket-id
```

1. Change ```container_name: oauth2-proxy-example1``` by replacing ```example1``` with the URL you'd like to secure. If you have a single domain, you can leave this as just ```oauth2-proxy```. This will only work with one domain name though. If you'd like to add multiple domain names you'll have to add multiple Oauth2 containers, so renaming now can help keep you organized. You can name the container anything you want though
2. Change these variables:
     * OAUTH2_PROXY_COOKIE_SECRET: 'SECURE KEY' <--- Use the ```openssl rand -base64 24``` in your terminal to generate this number. It will be random.
     * OAUTH2_PROXY_COOKIE_DOMAINS: '.example1.com'
     * OAUTH2_PROXY_WHITELIST_DOMAINS: '.example1.com'
3. Replace the variables in ```# Provider Config```. You'll get these numbers in Pocket ID in the next step when you create a new Pocket ID OIDC client.
4. ```OAUTH2_PROXY_REDIRECT_URL: 'https://auth.example1.com/oauth2/callback'``` <br><br>**IMPORTANT** if you are using multiple domain names, this will change. For example, if you had 'example1.com' and 'example2.com' you should change this URL to match the URL you want to use. If you wanted to use example2.com, then it becomes  ```OAUTH2_PROXY_REDIRECT_URL: 'https://auth.example2.com/oauth2/callback'```
5. Change ```- "auth.example1.com:[host-ip]"``` ```auth.example1.com``` should be replaced with your pocket-id URL. ```[host-ip]``` should be replaced with the ip address of the host machine. For example you might end up with ```- "auth.example1.com:192.168.1.100"```
# Config files
These files help automate our process with NPM a bit. In the folder for Nginx Proxy Manager, create a snippets folder inside of your data folder. In there we can create two files: server_auth_[url].conf and protected_locations.conf. So we'll have ```nginx_proxy_manager/data/snippets/server_auth_[url].conf``` and ```nginx_proxy_manager/data/snippets/protected_locations.conf```.

## 1. Server Auth Conf Files
These files will exist for each URL. You might only have one, you might have multiples. For organization I would name them something like ```server_auth_example1.conf```. 

### Example server_auth.conf file:
```
# Buffer Fix
proxy_buffer_size 128k;
proxy_buffers 4 256k;
proxy_busy_buffers_size 256k;

# Redirect to MAIN Auth
location @error401 {
    return 302 https://auth.example1.com/oauth2/start?rd=https://$host$request_uri;
}

# Connect to MAIN Proxy Container
location /oauth2/ {
    proxy_pass       http://oauth2-proxy-pocketid:4180;
    proxy_set_header Host                    $host;
    proxy_set_header X-Real-IP               $remote_addr;
    proxy_set_header X-Scheme                $scheme;
    proxy_set_header X-Auth-Request-Redirect $request_uri;
}
```

Make sure to change this line with your URL: ```return 302 https://auth.example1.com/oauth2/start?rd=https://$host$request_uri;```

## 2. Protected Locations file
This file will work for all URLs. No changes are needed.

```
auth_request /oauth2/auth;
error_page 401 = @error401;

auth_request_set $user $upstream_http_x_auth_request_preferred_username;
proxy_set_header Remote-User $user;
proxy_set_header X-User $user;
```
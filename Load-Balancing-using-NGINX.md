### Step One:
**Create Server One Container(172.17.0.2):**

**Create Dockerfile:**

`FROM nginx`

`COPY ./index.html /usr/share/nginx/html/index.html`

### Step Two:
**Create Server Two Container(172.17.0.3):**

**Create Dockerfile:**

`FROM nginx`

`COPY ./index.html /usr/share/nginx/html/index.html`

### Step Three:
**Create NGINX Container:**

**Create Dockerfile:**

```
FROM nginx
COPY ./nginx.conf /etc/nginx/conf.d/default.conf
```

**Create nginx configure file:**

```
upstream backend{
     server 172.17.0.2;
     server 172.17.0.3;
}
```

```
location / {
   proxy_pass   http://backend;
}
```
### Run the following commands:

```
sudo docker run -it --rm -p 8082:80 --name server1_container -d server1:latest
sudo docker run -it --rm -p 8083:80 --name server2_container -d server2:latest
sudo docker run -it -p 8084:80 --name load_balancer_container -d load_balancer:latest
```





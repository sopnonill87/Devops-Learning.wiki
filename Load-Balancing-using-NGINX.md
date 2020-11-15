### Processes:
Create a folder named server_one. Inside that folder create a html page named index.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nginx server1</title>
</head>
<body>
    <h1>Welcome from Server One</h1>
</body>
</html>
```
**Dockerfile for server_one:**
```
FROM nginx
COPY ./index.html /usr/share/nginx/html/index.html
```

Run command to build docker image for server_one: 
```
sudo docker build -t server_one .

```
To create container for server one: 
``` 
sudo docker run -it -p 8082:80 --name server_one_container -d server_one:latest
```

To get ip address of this server_one_container : 
```
sudo docker inspect server_one_container
```

**Using same procedure for server_two container to create index.html:** 
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nginx server2</title>
</head>
<body>
    <h1>Welcome from Server Two</h1>
</body>
</html>
```
**Dockerfile for server_two:**
```
FROM nginx
COPY ./index.html /usr/share/nginx/html/index.html
```

To create container for server two: 
```
sudo docker build -t server_two .

```
create server_two_container container : 
```
sudo docker run -it -p 8082:80 --name server_two_container -d server_two:latest
```

To get ip address of this server_two_container : 
```
sudo docker inspect server_two_container

```

**For creating nginx load balancer:**
```
upstream servers {
	server 172.17.0.2; #server_one_container
	server 172.17.0.3; #serer_two_container
}
server {
    listen       80;
    listen  [::]:80;
    server_name  localhost;

    location / {
        proxy_pass   http://servers;
    }
}
```

**Create Dockerfile for nginx_load_balancer:**
```
FROM nginx 
COPY ./nginx.conf /etc/nginx/conf.d/default.conf
```

Create docker image for nginx_load_balancer : 
```
sudo docker build -t nginx_load_balancer .
```

Create container for nginx_load_balancer : 
```
sudo docker run -it -p 8080:80 --name nginx_load_balancer_container -d nginx_load_balancer:latest
```

If we now hit in http://localhost:8080 and refresh it some times later, response messages will come from server_one and server_two.


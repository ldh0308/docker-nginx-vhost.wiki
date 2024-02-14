Welcome to the docker-nginx-vhost wiki!

## Dockerfile

### Step #1
```bash
$ pwd
/home/donghyuk/code/docker-nginx-vhost/serv-a

$ cd serv-a
$ vi Dockerfile
FROM nginx
COPY index.html /usr/share/nginx/html
```





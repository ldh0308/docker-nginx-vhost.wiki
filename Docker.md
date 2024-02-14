Welcome to the docker-nginx-vhost wiki!

## Dockerfile

### Step #1
```bash
$ pwd
/home/donghyuk/code/docker-nginx-vhost/serv-a
$ pwd
/home/donghyuk/code/docker-nginx-vhost/serv-b

$ cd serv-a
$ cd serv-b

$ vi Dockerfile (serv-a)
FROM nginx
COPY index.html /usr/share/nginx/html

$ cp ../serv-a/Dockerfile . (serv-b)

$ sudo docker build -t n-s-1:0.1.0 . // 빌드 이미지생성(serv-a)
$ sudo docker build -t n-s-2:0.1.0 . (serv-b)

$ sudo docker run -d --name s1-1 -p 9001:80 n-s-1:0.1.0  (serv-a)
8bacbf50c31687f2c9ad24802df0d006c888db73d5acf933f11098ed09e25d54
$ sudo docker run -d --name s1-2 -p 9002:80 n-s-2:0.1.0   (serv-b)
1e399cb20b11e3725c92fb5d6b80987482ca9cbf79d3fd7aca6a33ea6cc52f6b

- tree
.
├── README.md
├── lb
│   ├── Dockerfile
│   └── config
│       └── default.conf
├── nginx
│   └── Dockerfile
├── serv-a
│   ├── Dockerfile
│   └── index.html
└── serv-b
    ├── Dockerfile
    └── index.html


```





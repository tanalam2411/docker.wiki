Expose and port mapping
```
$ docker container run -d --expose 3000 -p 8080:80 nginx
```

Port mapping tcp and udp
```
$ docker container run -d -p 8080:80/tcp -p 8080:80/udp nginx
de2d5bca6a59a911288545c31875a1c6abe9610f554f63f94d52fd7e49f0272e

$ docker container port de2d5
80/udp -> 0.0.0.0:8080
80/tcp -> 0.0.0.0:8080
```

Random port mapping using capital P `(-P)`
```
$ docker container run -d -P nginx
093170c8aa8e8fe1d7d8d3e4e286a4f5068465fe87abbe2eee9704b06f16ebb1
$ docker container port 0931
80/tcp -> 0.0.0.0:32769
```


expose vs publish - 
  - https://stackoverflow.com/questions/22111060/what-is-the-difference-between-expose-and-publish-in-docker
  - https://stackoverflow.com/questions/40801772/what-is-the-difference-between-docker-compose-ports-vs-expose

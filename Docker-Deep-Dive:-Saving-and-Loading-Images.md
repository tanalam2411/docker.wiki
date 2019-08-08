**Saving and Loading Images**

Export an Image to a tar file.

- There are number of circumstances why you may need to go and export an Image as a `binary artifact`.
- For example, some may feel security concern with public registry, and also don't want to use a private registry.
Maybe there is a requirement for you to go and store all of your images into a binary repository, something like artifactry or nexus. And during the image build process, it gets distributed to your docker servers, using Jenkins.   


Syntax:
```bash
# Save one or more images to a tar archive:

docker image save <IMAGE> > <FILE>.tar

docker image save <IMAGE> -o <FILE>.tar

docker image save <IMAGE> --output <FILE>.tar

# Load an Image from a tar archive:

docker image load < <FILE>.tar

docker image load -i <FILE>.tar

docker image load --input <FILE>.tar
```


Example:
```bash
$ mkdir output && cd output

/output$ docker image save on2411/weather-app:latest --output weather-app-latest.tar
/output$ ls
weather-app-latest.tar

# inspect content of the tar file
/output$ tar tvf weather-app-latest.tar 
-rw-r--r-- 0/0            6786 2019-08-08 04:51 4c8d9f954000e9e6a8bfe5eeb95503fda411d936e1846fdfbeedceb55513ed2f.json
drwxr-xr-x 0/0               0 2019-08-08 04:51 52ed27a6927fe34e343899f6ac08923573b71a599d563d19d9bc0439ccf97495/
-rw-r--r-- 0/0               3 2019-08-08 04:51 52ed27a6927fe34e343899f6ac08923573b71a599d563d19d9bc0439ccf97495/VERSION
-rw-r--r-- 0/0             482 2019-08-08 04:51 52ed27a6927fe34e343899f6ac08923573b71a599d563d19d9bc0439ccf97495/json
-rw-r--r-- 0/0        72291840 2019-08-08 04:51 52ed27a6927fe34e343899f6ac08923573b71a599d563d19d9bc0439ccf97495/layer.tar
drwxr-xr-x 0/0               0 2019-08-08 04:51 63e73acfbcdd4c0a6aa8990ac6ef70f80d731dcd8c60cb38373cb0110d20f402/
-rw-r--r-- 0/0               3 2019-08-08 04:51 63e73acfbcdd4c0a6aa8990ac6ef70f80d731dcd8c60cb38373cb0110d20f402/VERSION
-rw-r--r-- 0/0             406 2019-08-08 04:51 63e73acfbcdd4c0a6aa8990ac6ef70f80d731dcd8c60cb38373cb0110d20f402/json
-rw-r--r-- 0/0         5796352 2019-08-08 04:51 63e73acfbcdd4c0a6aa8990ac6ef70f80d731dcd8c60cb38373cb0110d20f402/layer.tar
drwxr-xr-x 0/0               0 2019-08-08 04:51 a5ef7956070feeab139fa2eb73241eb219e8d69f6dc7f15cc682f0db42b18c5b/
-rw-r--r-- 0/0               3 2019-08-08 04:51 a5ef7956070feeab139fa2eb73241eb219e8d69f6dc7f15cc682f0db42b18c5b/VERSION
-rw-r--r-- 0/0             482 2019-08-08 04:51 a5ef7956070feeab139fa2eb73241eb219e8d69f6dc7f15cc682f0db42b18c5b/json
-rw-r--r-- 0/0            3584 2019-08-08 04:51 a5ef7956070feeab139fa2eb73241eb219e8d69f6dc7f15cc682f0db42b18c5b/layer.tar
drwxr-xr-x 0/0               0 2019-08-08 04:51 b20071e1ec422c8a9795b230331712167f8f30f520118c66fa956d6ed9e5c4b2/
-rw-r--r-- 0/0               3 2019-08-08 04:51 b20071e1ec422c8a9795b230331712167f8f30f520118c66fa956d6ed9e5c4b2/VERSION
-rw-r--r-- 0/0            1551 2019-08-08 04:51 b20071e1ec422c8a9795b230331712167f8f30f520118c66fa956d6ed9e5c4b2/json
-rw-r--r-- 0/0        21472768 2019-08-08 04:51 b20071e1ec422c8a9795b230331712167f8f30f520118c66fa956d6ed9e5c4b2/layer.tar
drwxr-xr-x 0/0               0 2019-08-08 04:51 da3607089edc740a1eb0c69bf3cdc95029e6f4e312cf5ff8854b85c8d3624eeb/
-rw-r--r-- 0/0               3 2019-08-08 04:51 da3607089edc740a1eb0c69bf3cdc95029e6f4e312cf5ff8854b85c8d3624eeb/VERSION
-rw-r--r-- 0/0             482 2019-08-08 04:51 da3607089edc740a1eb0c69bf3cdc95029e6f4e312cf5ff8854b85c8d3624eeb/json
-rw-r--r-- 0/0         5529600 2019-08-08 04:51 da3607089edc740a1eb0c69bf3cdc95029e6f4e312cf5ff8854b85c8d3624eeb/layer.tar
-rw-r--r-- 0/0             522 1970-01-01 05:30 manifest.json
-rw-r--r-- 0/0             101 1970-01-01 05:30 repositories
```


Compressing the tar file as `gzip`:
```bash
$ gzip weather-app-latest.tar
$ ls
weather-app-latest.tar.gz
```

If you're going to this as a binary artifact in an artifact repo, you're probably going to want to use a `CICD` tool to do this, something like Jenkins.


Delete the local copy of the image:
```bash
/output$ docker image rm on2411/weather-app:latest 
Untagged: on2411/weather-app:latest
```

Reimport the Image:
```bash
/output$ docker image load --input weather-app-latest.tar.gz 
Loaded image: on2411/weather-app:latest

/output$ docker image ls | grep on2411/weather-app
on2411/weather-app                 b301a90001b1524de26f9fdd92694e61cf2d3724   4c8d9f954000        20 hours ago        95.9MB
on2411/weather-app                 latest                                     4c8d9f954000        20 hours ago        95.9MB
```



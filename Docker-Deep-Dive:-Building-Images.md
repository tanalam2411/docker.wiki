**Building Images**

look `docker image build --help`

- `.` Period - Is the location of the Dockerfile.


```bash

$ cd weather-app/
/weather-app$ cp Dockerfile Dockerfile.test

/weather-app$ docker image build -t linuxacademy/weather-app:path-example1 -f Dockerfile.test .

/weather-app$ docker image build -t linuxacademy/weather-app:path-example2 --label com.linuxacademy.version=v1.8 -f Dockerfile.test .


```


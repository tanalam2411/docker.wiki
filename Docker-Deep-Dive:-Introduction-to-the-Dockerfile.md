Introduction to the Dockerfile

1) Dockerfiles are instructions on how to build an image
2) Instructions are nothing but commands.
3) Docker image consists of read-only layers.
4) Each layer represents a Dockerfile instruction.
5) Layers are stacked on top of one another.
6) Each layer creates an image.
7) Each layer is a delta(a finite increment) of the changes from the previous layer.
8) Images are build using the docker image build command.

Example:
Dockerfile
```bash
FROM ubuntu:15.04
COPY . /app
RUN make /app
CMD python /app/app.py
```

Layers:
  - *FROM* - creates a layer from the ubuntu:15.04 Docker image.
  - *COPY* - adds files from your Docker client's current directory.
  - *RUN* - builds your application with make.
  - *CMD* - specifies what command to run within the container when it starts.


General Guidelines:

- Keep containers as ephemeral(short) as possible.
- Follow Principle [6 of the 12 Factor App.](https://12factor.net/processes)
- Avoid including unnecessary file (Use .dockerignore).
- Use multi-stage builds to reduce size of your docker image.
  - In a multi-stage build two docker images are being build from one docker file.
  - The first images used to create your build artifact. This will include all the tools that are necessary to build
    your image as well as test it.
  - The second image that will be created, is where you copy your build artifact to, and this will have the necessary binaries and libraries to run your application. 
- Don't Install unnecessary packages.
- Decouple applications (Each container should only have one concern).
- Minimize the number of layers (Use multistage builds).
- Sort multi-line arguments (alfa numerically)

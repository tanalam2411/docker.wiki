**Docker** - 
  - An application that allows us to create, deploy and run other application inside Linux container(LXC). 
  - Its just an wrapper around Linux container.
  - It is not a replacement of LXC.

> Docker functionalites -
  - **Portable Deployment Across Machine** - Docker allows for the bundling of an application, and all its dependencies into a single object called a container. This container can be shipped to another docker enabled environment and bring up the application which will work for sure.

  - **Application-Centric** - Docker is optimized for deployment of applications instead of machines. 

  - **Automatic Build** - Docker allows for automatic assembly of containers from source code, with full control over dependencies. Developers are free to use chef, puppet, salt or any combination automation tools.

  - **Versioning** - Docker includes git like capabilities that allow for tracking version of containers, inspecting their differences and committing new versions. The ability to see history of a container is also included. 

  - **Sharing Images** - The Docker Hub makes it possible to share images and has been open-sourced so anyone can deploy their own private or public registry. 
  - **Tool Ecosystem** - Docker defines an API for automating and customizing of containers. Docker can be integrated with tools such as Salt, Mesos, Openstack Nova, Openstack horizon and Jenkins. 

![docker-engine-components-flow.png](https://github.com/tanalam2411/docker/blob/master/wiki/essential_container_concepts/docker-engine-components-flow.png)
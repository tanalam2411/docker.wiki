**Having Containers Start Automatically**

Restart flag and how to use it and set the restart policies for a container.

> By default, `restart` is set to no. So if docker deamon stops or the server restarts, those containers are not going to start back up.

**Auto-restarting**

To configure the restart policy for a container, use the --restart flag:
- **no**: The default. Do not automatically restart the container.
- **on-failure**: Restart the container if it exits due to an error, which manifests as a non-zero exit code.
- **always**: Always restart the container if it stops.
- **unless-stopped**: Similar to always, except that when the container is stopped, it is not restarted even after the Docker daemon restarts.
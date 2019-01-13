WIP THIS PAGE IS NOT READY FOR RELEASE YET

Yes, it's possible to run pastepwn as a Docker container. But there is some stuff to take notice of.

### Ports
If you want to use the pastepwn API, you need to give access to the port xxx.

Also make sure you...

### Getting started
You need to create a file called `pastepwn.py` in a folder, which you will mount into the Docker container. Best to choose some standalone directory, or simply create one such as `/opt/pastepwn/`.

You can run the container with the following command:

`docker run ...`

Or you can simply use docker-compose - you can read up on that in the next paragraph.

### Docker-Compose
It's easiest to use the already existing `docker-compose.yml` to have pastepwn running in no time. For that just create a directory such as `/opt/pastepwn/` and `cd` into it.
Put the `docker-compose.yml` file right into it - you can also use the following command when you are in the specified directory:  
`wget https://raw.githubusercontent.com/d-Rickyy-b/pastepwn/master/docker-compose.yml`


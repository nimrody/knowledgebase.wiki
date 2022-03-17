* [Containers in a few lines of code](https://news.ycombinator.com/item?id=23165157)

* [Docker flow - support tools for docker](https://www.dockerflow.com/)

* [Build containers the hard way](https://containers.gitbook.io/build-containers-the-hard-way/)

### Commands


* Show stats with container names: 

    docker stats $(docker ps --format '{{.Names}}')
    docker stats --format "table {{.Name}}\t{{.Container}}\t{{.CPUPerc}}\t{{.MemUsage}}" # in docker 1.13

### Notes

* [Docker networking internals](https://www.securitynik.com/2016/12/docker-networking-internals-how-docker_16.html)

* [Demystifying container networking](http://blog.mbrt.it/2017-10-01-demystifying-container-networking/?utm_source=webopsweekly&utm_medium=email)

* [Running Docker on RHEL](https://hackernoon.com/how-to-properly-run-docker-on-rhel-and-friends-d055754414e5#.mc3qvsszr)

* [nsenter](https://github.com/jpetazzo/nsenter) - enter the container

* [Attach a volume to a running container using nsenter](https://jpetazzo.github.io/2015/01/13/docker-mount-dynamic-volumes/)

* [Deploying Docker using AWS ECS service](http://www.ybrikman.com/writing/2015/11/11/running-docker-aws-ground-up/)

* [Portainer - GUI for deploying docker](https://media-glass.es/portainer-the-ui-for-docker-d067f6335f23#.nytg9fsfo)

* Run bash in a new container: `docker run -i -t openjdk`

* [Rebuild docker - rubber docker](https://github.com/Fewbytes/rubber-docker)

* [Containers from scratch](https://ericchiang.github.io/post/containers-from-scratch//)

* [Docker command line tips](https://hackernoon.com/everyday-hacks-for-docker-37e92188d9e8#.rb25nxeo2)

* [What's new in Docker 1.13](https://www.cloudshare.com/blog/whats-new-docker-1-13)

### Various

* [Debugging a container from another container](https://medium.com/@rothgar/how-to-debug-a-running-docker-container-from-a-separate-container-983f11740dc6#.9vig482bp)

* [Expose port on a running container (*danger!*)](http://stackoverflow.com/questions/19897743/exposing-a-port-on-a-live-docker-container)

* Standard daemon docker `run` command:

    docker run --restart=always --log-opt max-size=50m --log-opt max-file=3 -d $registry/crawler

  (Sets log rotation, automatic restart and daemon mode `-d`)


* Search for container with a known parent image

    sudo docker ps -f "ancestor=172.31.20.212:5000/admin"

* Remove all containers (running or not)

    docker ps -a -q | xargs --no-run-if-empty docker rm -f

* Remove all images

    docker images -a -q | xargs --no-run-if-empty docker rmi -f

* Run image with different entry point
 
    sudo docker run -it --rm  --entrypoint /bin/bash  fe8355e3e11e    

* More cleanup

  *  Delete 'exited' containers

    docker rm -v $(docker ps -a -q -f status=exited)

  * Delete 'dangling' images

    docker rmi $(docker images -f "dangling=true" -q)

  * Delete 'dangling' volumes

    docker volume rm $(docker volume ls -qf dangling=true)

### Configuring dockerd


* Change docker directory - in /etc/sysconfig/docker

    OPTIONS="--default-ulimit nofile=1024:4096 -g /vol/b/data/docker"

### Private registry

* Add to `/etc/sysconfig/docker` the line `OPTIONS="--default-ulimit nofile=1024:4096 --insecure-registry 172.31.20.212:5000"` 
  (or for Fedora edit the `INSECURE_REGISTRY` env variable)


* On AWS use the local VPC addresses.

* use the following to get list of "repositories"

    http://localhost:5000/v2/_catalog

  then for each repository get the list of tags

    http://localhost:5000/v2/crawler/tags/list

  and data for specific tag using:

    http://localhost:5000/v2/crawler/manifests/<tag-name>

* Run local registry on a specified directory (`/vol/b/registry`)

    docker run -d -p 5000:5000 --restart=always --name registry \
        -v /vol/b/registry:/var/lib/registry \
        registry:2

* Docker images live in `/var/lib/docker/image/devicemapper/imagedb/content/sha256`


### Images

* [ELK docker](https://github.com/deviantony/docker-elk)

* [Tinyproxy](https://hub.docker.com/r/dannydirect/tinyproxy/). Run like

    sudo  docker run -d --name='tinyproxy' -p 6666:8888 dannydirect/tinyproxy:latest ANY

  and open the port 6666 using AWS console


### AWS 

* [Switching from devicemapper to overlayFS in ECS](https://github.com/aws/amazon-ecs-agent/issues/746)

  Add the following to `/etc/sysconfig/docker-storage`:

    DOCKER_STORAGE_OPTIONS="--storage-driver overlay2"

* For AWS logs need to add the following to `/etc/sysconfig/docker`

    export AWS_ACCESS_KEY_ID=aaaaaaaaaaaaa
    export AWS_SECRET_ACCESS_KEY=kkkkk
    export AWS_REGION=us-west-2

  This file is sourced by /etc/init.d/docker (sysv init script). Must `sudo
  service docker restart` to make docker find these environment variables.

  Furthermore, `docker run` needs the following parameters:

    --log-driver=awslogs --log-opt awslogs-region=us-west-2 --log-opt awslogs-group=prod --log-opt awslogs-stream=$module

* Enable live reload (restart docker without taking down containers)

    cat /etc/docker/daemon.json
    {
            "live-restore": true
    }

### Registry

* [VMware harbor registry](https://github.com/vmware/harbor)

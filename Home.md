# Welcome to the ukiyo wiki!

## Introduction

ukiyo is a push based container update tool that acts as a watcher for docker containers. It will run alongside with the other running containers and will be responsible for automatic updates and schedule container deployment time. Updates will be based on push based model compared to existing solutions such as [watchtower](https://github.com/containrrr/watchtower) and [ouroboros](https://github.com/pyouroboros/ouroboros).

Push events will be received from ukiyo via the docker registry webhooks. Docker registries provide webhooks to subscribe and listen to image changes. Locally running images will change only after such an event is received by ukiyo. 

ukiyo itself runs as a Docker container or else runs as a separate background process a daemon.

## Architecture
![ukiyo architecture diagram](images/diagram.PNG)

## Components
* Push manager (webhooks configuration)
* Container manager
* Scheduler

## Specific features
* The ukiyo push manager act as a webhook listener and only identifies the latest tag according to the time that the image is pushed and not consider the versioning of the docker tag.  For instance, the latest tag of an image “x” is v 4.0 but if a docker user pushed an image with a v 2.0 tag, ukiyo identifies v 2.0 as the latest tag without considering versioning.

* ukiyo support to expose multiple external ports and maintain a log file thus users can view the cache data using CLI command. Not only that, but the user can view the status of the scheduled events in a table view.

* ukiyo will automatically complete the deployment on the fly or the scheduled time, but deployment should be scheduled at least before 5min [IST zone].

## Execution modes
Two modes of execution

* As a container running alongside other containers (Should mount docker.sock to run docker commands inside the ukiyo docker container)
* As a standalone executable

## Run ukiyo agent

```sh
$ docker run -d \
     -p 8080:8080 \
     -- name ukiyo \
     -v /var/run/docker.sock:/var/run/docker.sock \
     -v /home/reinventor/dbs:/dbs \
     agentukiyo/ukiyo
```
## ukiyo preview

[_ukiyo container_](https://hub.docker.com/r/agentukiyo/ukiyo) 

[_ukiyo demo video_](https://drive.google.com/file/d/1AsjIcbLw9I8kf_h2IHG2exAr12GpW5Gs/view?usp=drivesdk)

## References

* [Docker Documentation](https://docs.docker.com/)
* [Docker Swam](https://docs.docker.com/engine/swarm/)
* [Go DockerClient](https://github.com/fsouza/go-dockerclient)
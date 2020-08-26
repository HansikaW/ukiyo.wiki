# Usage Overview

**Run ukiyo container as a background process**

Pull the container/ukiyo image into a docker environment. Since the ukiyo code needs to interact with the Docker API in order to monitor the running containers, you need to mount var/run/docker.sock into the container with the `–v` flag when you run it. In the mounted `dbs` folder all the credentials and token will be saved in JSON format and you can find the log file via that mounted path.

```sh
$ docker run -d \
     -p 8080:8080 \
     -- name ukiyo \
     -v /var/run/docker.sock:/var/run/docker.sock \
     -v /home/ukiyo/dbs:/dbs \
     agentukiyo/ukiyo:tag
```

**Add webhook to your Docker hub repository**
```
http:{serverIP}:8080/ukiyo-web-hook
```
For pull the containers, require the save Docker Hub authentications inside the ukiyo agent. Therefore you need to use curl or postman request to save the Docker keys.

**Add your own docker registry details**
```sh
curl -X POST  \
-H "Accept: Application/json" \
-H "Content-Type: application/json" http://{serverIP}:8080/save-container-access-keys \
-d  '{"username":"docker registry name","desc":"docker registry description",
"accessToken":"docker registry accesstoken","email":"your email",
"serverAddress":"http://docker.io/v1"}'
```

**Update your own docker registry details**
```sh
curl -X POST  \
-H "Accept: Application/json" \
-H "Content-Type: application/json" http://{serverIP}:8080/edit-container-access-keys \
-d  '{"username":"docker registry name","desc":"docker registry description",
"accessToken":"docker registry accesstoken","email":"your email",
"serverAddress":"http://docker.io/v1"}'
```

**Delete your docker registry details**
```sh
curl -X DELETE  \
-H "Accept: Application/json" \
-H "Content-Type: application/json" http://{serverIP}:8080/delete-container-access-keys/{registryname}
```

Ukiyo will do the deployment in order to configured deployment details. Using save-repository-scheduled-time API you can apply the deployment on the fly or scheduled time. The deployment schedule should make at least before 5min and can schedule any future date.

**Add your deployment details and set schedule deployment time**
```sh
curl -X POST  \
-H "Accept: Application/json" \
-H "Content-Type: application/json" http://{serverIP}:8080/save-repository-scheduled-time \
-d  '{"name": "repository name",
"bindingPort": [{ "exportPort": "8180", "internalPort": "80" }, 
{ "exportPort": "443", "internalPort": "443" }], 
"scheduledTime": "Aug 17 2020 00:40:50 AM", "scheduledDowntime": false}'
```

**Change the deployment schedule**
```sh
curl -X POST  \
-H "Accept: Application/json" \
-H "Content-Type: application/json" http://{serverIP}:8080/edit-repository-scheduled-time \
-d  '{"name": "repository name",
"bindingPort": [{ "exportPort": "8180", "internalPort": "80" }, 
{ "exportPort": "443", "internalPort": "443" }], 
"scheduledTime": "Aug 17 2020 00:40:50 AM", "scheduledDowntime": true}'
```

**Delete your deployment details**
```sh
curl -X DELETE  \
-H "Accept: Application/json" \
-H "Content-Type: application/json" http://{serverIP}:8080/remove-repository-scheduled-time/{repositoryname}
```
### View Scheduled history

Ukiyo can display the scheduled status and history of last 10 events. 

* **Ukiyo Caching Table**

Ukiyo support for the display own cache data to the user. User can get the scheduled details on events and table will be updated in every 30sec and recongnize new scheduled events.
![ukiyo cache table](images/cache.png)

* **Ukiyo History**

Ukiyo provide the history view option and it’s include last 10 events. The table will be clear 4min after the last event.
![ukiyo history table](images/History.png)




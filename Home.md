# Getting started

## Prerequisites

### Windows

* [Docker desktop](https://www.docker.com/products/docker-desktop) installed

Initialize docker with command below:

`docker swarm init`

### Mac

* [Docker desktop](https://www.docker.com/products/docker-desktop) installed

Initialize docker with command below:

`docker swarm init`

### Linux

* [Docker](https://www.docker.com/) installed

Initialize docker with command below:

`docker swarm init`

### Installation

1. Download [Cogboard](https://github.com/Cognifide/cogboard/raw/master/cogboard.zip)

2. Extract downloaded archive

3. Start Cogboard by executing below command from root folder of extracted archive

`docker stack deploy -c ./cogboard-compose.yml cogboard`

`docker stack rm cogboard` - use to un-deploy

# Configuration
* [Web Socket Config](web-socket-configuration)
## Endpoints
TODO
## Credentials
TODO
## Widgets
### AEM Bundle Info
### AEM Healthcheck
### Bamboo Deployment
### Bamboo Plan
### Checkbox
### Iframe Embed
### Jenkins Job
#### Configuration:
* `Endpoint` - choose Jenkins endpoint*
* `Schedule Period` - time interval between executions | recommended: `300000` (5min)
* `Path` - path to the job | example: `/job/ProjectName/job/build-name`


`*` example Jenkins Endpoint props:
```js
  {
    id: "endpoint1",
    label: "Jenkins Endpoint",
    url: "http://internal.url or http://ip.address",
    publicUrl: "https://external.url",
    user: "user.name",
    password: "pass"
  }
```
### Service Check
#### Configuration:
* `Schedule Period` - time interval between executions | recommended: `300000` (5min)
* `Path` - service url | example: `http://service.com/login`
* `Expected Status Code` - status code that is expected for this service | default: 200
### SonarQube
#### Configuration:
* `Endpoint` - choose Jenkins endpoint*
* `Schedule Period` - time interval between executions | recommended: `300000` (5min)
* `Key` - project key | example: `com.cognifide.zg:com.cognifide.zg:stable`
* `ID` - dashboard id| example: `68496`
* `Metrics` - choose metrics which you would like to show

#### Where to find `Key` and `Index` ?
1. Go to `<sonarqube_host>/dashboard/index`
2. Click on project from list
3. Project page opens:  
   * In URL you will find `ID` number | <sonarqube_host>/overview?id=`316488`  
   * On a page (upper-right corner) you will find `Key`

`*` example SonarQube Endpoint props:
```js
  {
    id: "endpoint2",
    label: "SonarQube Endpoint",
    url: "http://internal.url or http://ip.address",
    publicUrl: "https://external.url",
    user: "user.name",
    password: "pass"
  }
```
### Text
### Whitespace
### World Clock
        
        
* [Jenkins Job Widget](Jenkins-Job-Widget)
* [SonarQube Widget](SonarQube-Widget)
* [Service Check Widget](Service-Check-Widget)

* [Debuging](Debuging)


# Development:
TODO
## Widget development
* [Widget development](Widget-development)

### Backend
TODO
### Frontend
TODO
# Backup
Configuration persistence is achieved with [Docker Volume](https://docs.docker.com/storage/volumes/) feature.  
* Config is stored under `<project_root>/mnt/config.json`.  
* Config can be backed-up or even versioned with git - in order to backup `config.json` make a git repository from `mnt` folder and backup it like any other file in a project.

#### `config.json` will be persistent even after new docker container was created.
#### No automatic feature for backup config is currently implemented.
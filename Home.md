## Getting started

### Prerequisites

* [Docker](https://www.docker.com/)

### Setup

Create a directory for your Cogboard instance and create a compose file inside named:
`cogboard-compose.yml` with the snippet below:

```
    version: "3.7"
    
    services:
      backend:
        image: "cogboard/cogboard-app:latest"
        volumes:
          - "./mnt:/data"
    
      frontend:
        image: "cogboard/cogboard-web:latest"
        depends_on:
          - "backend"
        ports:
          - "10080:80"
```

Initialize docker and deploy app:

`docker swarm init`

`docker stack deploy -c ./cogboard-compose.yml cogboard`

### Configuration
* [Config Backup](Config-Backup)  
* [Web Socket Config](web-socket-configuration)
* [Debuging](Debuging)

#### Widgets:
* [Jenkins Job Widget](Jenkins-Job-Widget)
* [SonarQube Widget](SonarQube-Widget)
* [Service Check Widget](Service-Check-Widget)

#### Development:
* [Widget development](Widget-development)
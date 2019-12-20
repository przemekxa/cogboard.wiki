## Getting started

### Prerequisites

* [Docker](https://www.docker.com/)

### Setup

Create a directory for your Cogboard instance,
inside your new directory create directory:
* `mnt`

and in `mnt` create directory: 
* `content`

Your file structure should look like this:

```
    cogboard
        /mnt/content
        cogboard-compose.yml
```

 and in the main directory create a compose file named:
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
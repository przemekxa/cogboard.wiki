## Getting started

### Prerequisites

* [Docker](https://www.docker.com/) installed
([Docker desktop](https://www.docker.com/products/docker-desktop) on Windows)

Initialize docker with command below:

`docker swarm init`

### Setup

1. Download [Cogboard](https://github.com/Cognifide/cogboard/raw/CLAN6-135-Setup-project-instruction/cogboard.7z)

2. Unzip it

3. Open your unzipped directory

4. Start Cogboard with command below:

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
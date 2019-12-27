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

## Endpoints

## Credentials

## Widgets

* [Jenkins Job Widget](Jenkins-Job-Widget)
* [SonarQube Widget](SonarQube-Widget)
* [Service Check Widget](Service-Check-Widget)

* [Config Backup](Config-Backup)  
* [Web Socket Config](web-socket-configuration)
* [Debuging](Debuging)


# Development:

## Widget development
* [Widget development](Widget-development)

### Backend

### Frontend

# Backup
# Welcome to the SAPIENTA wiki! #


SAPIENTA is currently going through a transformation into a set of [containerised](https://www.docker.com/) microservices that communicate over a [RabbitMQ](https://www.rabbitmq.com/) bus.

## Users ##
To use SAPIENTA - visit our existing hosted solution [here](http://sapienta.papro.org.uk)

## Hosts ##

If you want to host your own instance of SAPIENTA - or more likely are me in a couple of years time and have forgotten how to deploy SAPIENTA, look no further

* [Install docker](https://docs.docker.com/installation/)
* [Install docker-compose](https://docs.docker.com/compose/#installation-and-set-up)
* [Add SAPIENTA ca certificate](AddDockerCACert)
* [Download and run docker-compose script](DockerComposeScript)

## Configure ##

How to [configure SAPIENTA](https://bitbucket.org/partridge/sapienta/wiki/Configuration) and make sure it knows where the various data models are.

## Developers ##

If you want to develop or make changes to the services that are integrated into SAPIENTA then you'll need to pay close attention to the following:

1. [Clone the repository](GitCloning)
2. [Build the project in developer mode](BuildDeveloper)
3. [Build and publish docker images](BuildDocker)

## Training ##

To retrain the pipeline read the [training](TrainingPipeline) page

**nb: the rest of this page is for the old pipeline**

-------

Read an extensive installation guide for SAPIENTA [here](Installation) 

Read about how to configure SAPIENTA for commandline annotation [here](Configuration) and as a web service/annotation server [here](ServerConfiguration)

I've made some notes on the [training](Training) pipeline for Python.
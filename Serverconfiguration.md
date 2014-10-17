# SAPIENTA Server Configuration


## Introduction
SAPIENTA for Python can be configured as a scalable web service that offers automated CoreSC annotation. This functionality relies upon three distinct components:

* A web frontend that allows users to submit jobs via an HTML form or REST API
* a job coordinator that is used to enqueue and retrieve annotation jobs
* (one or more) workers that carry out the actual conversion, sentence splitting and annotation and return their results to the coordinator.

These three components communicate using a dialect of [XMLRPC](http://en.wikipedia.org/wiki/XML-RPC) over the HTTP protocol. This protocol is [built into python](http://docs.python.org/2/library/xmlrpclib.html) by default, making it a convenient medium for comms between SAPIENTA processes - especially those running on separate physical machines.

## Configuring the Coordinator

The coordinator component is responsible for managing the queue of annotation jobs and allocating jobs to workers that are known to be idle. It can be considered one of the most important parts of the SAPIENTA server ecosystem and should be run on a stable machine which is visible to (can be connected to from) all workers and the web frontend.

### Configuration values

The coordinator module requires the following values to be set in the configuration file:

* `COORD_ADDRESS` - the IP address or hostname that the coordinator server should listen on, by default 0.0.0.0 will listen on all outgoing interfaces.
*  `COORD_PORT` - the TCP port that the coordinator server should listen on, by default 1234 is used.
* `OUTPUT_DIRECTORY` - this is the directory to which annotated papers are written. It is recommended that this path is on a storage device with a lot of free space and that the directory is regularly purged (via the use of a cron job or similar).

The coordinator port and hostname to listen on can also be set on the commandline via the `--port` and `--host` options.

By default, the coordinator will run its own local worker. This can be turned off using `--workers 0` at the commandline. Alternatively, the following values must be set in the configuration file:

* `WORKER_ADDRESS` - this is the IP address or hostname that the worker server will listen on, this defaults to '0.0.0.0'
* `WORKER_PORT` - This is the TCP port that the worker server will bind to. By default this is 1235.

## Running the coordinator module (and workers)
The coordinator is run using the commandline program: `sapientmaster` It should log its activity to STDOUT and register itself as a listener on the specified host/port immediately.

## Configuring and running the web frontend

The web frontend allows user-friendly communication between the coordinator and end user. Users can upload PDF and XML files to the annotated and download the results. The web server can be run as a standalone application using `sapientaweb` or (the recommended option) integrated with an existing web server such as Apache or nginx. 

The webserver uses the location specified in `OUTPUT_DIR` to store uploaded files. The webserver and coordinator should reside on the same physical machine.

If you are running the webserver standalone using the `sapientaweb` script, you can set the port to serve on using the -p or --port commandline options.

## Adding more workers

If you want to increase the processing capacity of your installation, you can install SAPIENTA on separate machines and register them with the coordinator module.

Firstly, you'll need to set `WORKER_ADDRESS` and `WORKER_PORT` in the new machine's configuration file. In this case `WORKER_ADDRESS` needs to be the external hostname or IP address of the worker machine so that the coordinator knows where to send its data payloads.

You can then run the worker using the commandline program `sapientworker`:
    
    sapientworker -p <number of processes> <coordinator address> <coordinator port>

The worker will then automatically register itself with the coordinator and start processing papers.
# Description
This document contains the main information about the current repository.
# What is upVibe-server?
The upVibe-server is part of an upVibe project. From the client's point of view server is one REST application, but actually it is a set of dockerized applications, where the REST server is an entry point, a work orchestrator, and sometimes an executor.
The server's main obligations are:
* Access management
* Tasks redirection to the workers
* Execution of simple tasks(e.g. messaging between users)<br/>

The client is located in the following repository: https://github.com/denbykov/upVibe-client.
upVibe-server is a part of the upVibe project. From the client's point of view server is one REST application located somewhere, but actually it is a set of dockerized applications, where the REST server is an entry point and main orchestrator.
Server's main obligations are:
* Access management
* Tasks redirection to the workers
* Execution of simple tasks(e.g. messaging between users)
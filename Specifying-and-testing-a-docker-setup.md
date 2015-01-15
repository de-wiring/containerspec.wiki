This blog post is about test driven infrastructure in a docker-enabled environment. It shows how to specify and execute tests 

* about what images are stored on local docker storage,
* what properties these images have (i.e. where they come from) and
* wether images comply to certain standard (i.e. pre-defined ports to be exposed).
* about running containers,
* what images they're build on,
* what properties they have (i.e. run as non-root, expose ports),
* about containers being linked to other containers.

It uses ruby, (serverspec)[www.serverspec.org] and cucumber to express these tests and make them executable in a very convient way, since the execution "engine" is shipped as a container as well. That means we can use containers to test a container setup!
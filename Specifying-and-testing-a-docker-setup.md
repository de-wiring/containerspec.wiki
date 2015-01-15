This blog post is about test driven infrastructure in a docker-enabled environment. It shows how to specify and execute tests 

* about what images are stored on local docker storage,
* what properties these images have (i.e. where they come from) and
* wether images comply to certain standard (i.e. pre-defined ports to be exposed).
* about running containers,
* what images they're build on,
* what properties they have (i.e. run as non-root, expose ports),
* about containers being linked to other containers.

It uses ruby, [serverspec](www.serverspec.org) and cucumber to express these tests and make them executable in a very convient way, since the execution "engine" is shipped as a container as well. That means we can use containers to test a container setup!

But why do this, why put labour into testing infrastructure things? Because

* ... this way, developers or architects are able to specify not only a single service, but a system composed of services, running as containers on a single host. An "environment", whether this be development, staging or production.
* ... this Specification is portable and can be executed on other hosts to ensure that environments are built identically.
* ... it can be used as a security measure, to ensure having the right containers in place, configured correctly.
* ... it is a readable way of monitoring: yet written nagios checks like `docker ps | grep .. | wc -l` to check something? 
 
## Start

The only prerequisite is docker, so let's start by pulling our serverspec and cucumber containers:

```
$ docker pull dewiring/spec_serverspec
$ docker pull dewiring/spec_cucumber
```

To describe a setup, we would also need containers to test against. Pull some more images to play with:

```
$ docker pull nginx:1.7.8
$ docker pull node:0.10.33-slim
$ docker pull redis:2.8.12
```

First step would be to express that we expect these images to be present on local storage. Let's try this using serverspec:

```
$ mkdir serverspec && cd serverspec
$ cat >image_exists_spec.rb <<EOF
describe image 'nginx:1.7.8' do 
  it { should exist }
end

describe image 'node:0.10.33-slim' do 
  it { should exist }
end

describe image 'redis:2.8.12' do 
  it { should exist }
end

EOF
```

More infos on serverspec and its syntax can be found on its [resource type page](http://serverspec.org/resource_types.html)

```
$ 
```


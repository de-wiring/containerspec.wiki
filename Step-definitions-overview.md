This page describes step definitions for images and containers.

A good overview can also be found in the test cases:

- [tests/core-tests/features](https://github.com/de-wiring/containerspec/tree/master/tests/core-tests/features)
- [tests/example-tests/features](https://github.com/de-wiring/containerspec/tree/master/tests/example-tests/features) 

## Images

### Given

Given clauses are optional, in case images need to be pulled first.

| Definition/Example | what it does |
| -----------| -----------|
|Given i pull '([^:]+)'|Add tags latests, pulls the image :latest from docker index|
|Given i pull '(.\*):(.\*)'|Pulls the image from docker index|

### When

All images on local docker storage can be tested, probably not all at once, but only subsets. A _When_ matcher is needed to select images for further inspection. Only images matching the When-criteria are considered.

| Definition/Example | what it does |
| -----------| -----------|
|When there are images|selects all images on local storage for further inspection|
|When there are images with repo '(.\*)'|Selects all images with given repository (i.e. 'debian', 'debian:latest', 'debian:jessie') that are on local storage, for further inspection|
|When there are images with tags like '(.\*)'|Uses parameter as a _regular expression_ and select all images on local storage which Repository/Tag Strings match it, for further inspection, i.e. 'web[0-9]'|
|When there are images tagged '(.\*)'/|Selects image with exact matching tag, i.e. 'my_nginx:1.2.3.4' |

### Then

After selecting subsets of images with _When_, _Then_ tests for fields to be present (or not present). It internally makes an api call to `docker inspect` after finding out what fields to look for. Images where given patterns do NOT apply are collected and printed out in error message.

| Definition/Example | what it does |
| -----------| -----------|
|Then '(.\*)' should be set|checks if given field is set (non-null, not empty if array or map), i.e. 'Author'|
|Then '(.\*)' should not be set|checks if given image field is not set|
|Then '(.\*)' should be '(.\*)'|checks if image field is exact string, i.e. 'Author' should be 'me@me.com'|
|Then '(.\*)' should not be '(.*)'|checks if image field is not exact string, i.e. 'Author' should not be 'me@me.com'|
|Then '(.\*)' should be like '(.\*)'|checks if image field matches regular expression, i.e. 'Author' should be like '.*@mycompany'|
|Then '(.\*)' should not be like '(.\*)'|checks if image field matches regular expression, i.e. 'Author' should not be like '.*@mycompany'|

Fields in a result of `docker inspect` are hierarchical, some fields are contained in sections name 'Config' oder 'ContainerConfig'. The keyword `within` points to subsections.

| Definition/Example | what it does |
| -----------| -----------|
| Then within ([^ ]\*), '(.\*)' should be like '(.\*)'|Looks in subsection (1st param) for (2nd) param, treats 3rd param as regular expression and checks for a match, i.e. within Config, 'Env' should be like 'NGINX_VERSION=1.7.8-1~wheezy' |
| Then within ([^ ]\*), '(.\*)' should not be like '(.\*)'|inverse of the above |
| Then within ([^ ]\*), '(.\*)' should be '(.\*)'|Looks in subsection (1st param) for (2nd) param,checks if 3rd param matches the field value exactly, i.e. within Config, 'Workdir' should be '/data' |
| Then within ([^ ]\*), '(.\*)' should not be '(.\*)'|inverse of the above|
| Then within ([^ ]\*), '(.\*)' should be set|Looks in subsection (1st param) for (2nd) param,checks if field value is set and not-empty, i.e. within Config, 'Env' should be set |
| Then within ([^ ]\*), '(.\*)' should not be set|inverse of the above|
 

# Containers

Clauses containers work on existing (not-running) and running containers. They are selected using _When_-Clauses

## When

| Definition/Example | what it does |
| -----------| -----------|
|when there is a ([running ]\*)container named '(.\*)'|Select running/existings containers (1st param) with exact name matches, i.e. when there is a running container name 'nginx_1_of_10' / when there is a container named 'registry'|
|when there are ([running ]\*)containers named like '(.\*)'|Same as above, but selects multiple containers by treating 2nd param as a regular expression, i.e. when there are running containers named 'web[0-9]'|

## Then

Likewise to image clauses, _Then_ clauses use `docker inspect` to evaluate fields and compare the results.

### Generic field comparison

For top-level fields and fields in subsections.

| Definition/Example | what it does |
| -----------| -----------|
|then container '(.\*)' should be like '(.\*)'|Inspection field (1st param) should match 2nd parameter, treated as a regexp|
|then container '(.\*)' should not be like '(.\*)'|Inverse of the above|
|then within container ([^ ]\*), '(.\*)' should be '(.\*)'|i.e.  then within container HostConfig, 'Privileged' should be 'false'|
|then within container ([^ ]\*), '(.\*)' should not be '(.\*)'|inverse of the above, i.e.  within container HostConfig, 'Privileged' should not be 'true'|
|then within container ([^ ]\*), '(.\*)' should be like '(.\*)'|as above, but treats 3rd param as a regular expression i.e.  within container Config, 'Env' should be like 'TESTKEY1=TESTVALUE1'|
|then within container ([^ ]\*), '(.\*)' should not be like '(.\*)'|inverse of the above, i.e.  within container Config, 'Env' should not be like 'non=existing'|

This sounds too generic, so additional matchers are helpful for better readability:

| Definition/Example | what it does |
| -----------| -----------|
|then (it\|they) should run privileged|Checks if container(s) run(s) 'privileged'|
|then (it\|they) should not run privileged|Inverse of the above|
|(it\|they) should run on image '(.*\)'| Checks that containers are created from given image, i.e. they should run on image 'debian:jessie' |

**Environment**

| Definition/Example | what it does |
| -----------| -----------|
|then its environment should include '(.\*)'|Checks if container environment variables include given one, i.e. Then its environment should include 'TESTKEY1'|
|then its environment should not include '(.\*)'|Inverse, i.e. Then its environment should not include 'nonexisting'|

**Volumes**

| Definition/Example | what it does |
| -----------| -----------|
|then container volume '(.\*)' should be mounted|Checks if container defines a volume mount with given name, i.e. Then container volume '/media' should be mounted|
|then container volume '(.\*)' should not be mounted|Inverse, i.e.  container volume '/var' should not be mounted|
|then container volume '(.\*)' should be mounted read-only|As above, but additionaly checks for volume being mounted read-only|
|then container volume '(.\*)' should be mounted to host volume '(.\*)'|As above, but additionally checks host-side of volume mount, i.e. container volume '/media' should be mounted to host volume '/tmp'|
|(it\|they) should have volumes from '(.\*)'|Checks if containers mount volumes from other containers, i.e. it should have volumes from 'db'|
|(it\|they) should not have volumes from '(.\*)'|Inverse|


**Ports**

| Definition/Example | what it does |
| -----------| -----------|
|then container[s]* should expose port '([^ ]\*)'|Checks if port expose map include given port, i.e. container should expose port '9090'|
|then container[s]* should not expose port '([^ ]\*)'|Inverse, i.e. container should not expose port '22'|
|then container[s]* should expose port '([^ ]\*)' on host port '(.\*)'|Checks host side of port, i.e.  container should expose port '9090' on host port '8080'|

**User**

| Definition/Example | what it does |
| -----------| -----------|
|(it\|they) should run as user '(.\*)'| Checks if containers run under given user identity, i.e. it should not run as user 'tomcat'|
|(it\|they) should not run as user '(.\*)'| Inverse, i.e. it should not run as user 'root'|
|(it\|they) should not run as root| as above, short form for root|

**Linking**

| Definition/Example | what it does |
| -----------| -----------|
|(it\|they) should be linked to '([^ ]+)'|Checks if containers are linked to another container, i.e. it should be linked to 'amb1'|
|(it\|they) should be not linked to '([^ ]+)'|Inverse.|
|(it\|they) should be linked to '([^ ]+)' with name '(.\*)'|As above, but also check for link name, i.e. it should be linked to 'amb1' with name 'ambassador'|



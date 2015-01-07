This page describes step definitions for containers and images.

## Images

### Given

| Definition | Example | what it does |
| -----------| -----------| -----------|
|/^i pull '([^:]+)'$/|Given i pull 'debian'|Add tags latests, pulls the image :latest from docker index|
|/^i pull '(.*):(.*)'$/|Given i pull 'debian:jessie'|Pulls the image from docker index|

### When

All images on local docker storage can be tested, but one probably want to test all images at once, but only subsets. A _When_ matcher is needed to select images for further inspection.

| Definition | Example | what it does |
| -----------| -----------| -----------|
|/^there are images$/|When there are images|selects all images on local storage for further inspection|
|/^there are images with repo '(.*)'$/|When there are images with repo 'debian'|Selects all images with repository 'debian', i.e. debian:latest, debian:jessie, that are on local storage, for further inspection|
|/^there are images with tags like '(.*)'$/|When there are images with tags like 'my_nginx'|Uses parameter as a _regular expression_ and select all images on local storage which Repository/Tag Strings match it, for further inspection, i.e. 'my_nginx:1.2.3.4' or 'my_nginx:latest'|

This page describes step definitions for containers and images.

## Images

### Given

Given clauses are optional in case, images need to be pulled first.

| Definition/Example | what it does |
| -----------| -----------|
|Given i pull '([^:]+)'|Add tags latests, pulls the image :latest from docker index|
|Giveni pull '(.*):(.*)'|Pulls the image from docker index|

### When

All images on local docker storage can be tested, probably not all at once, but only subsets. A _When_ matcher is needed to select images for further inspection. Only images matching the When-criteria are considered.

| Definition/Example | what it does |
| -----------| -----------|
|When there are images|selects all images on local storage for further inspection|
|When there are images with repo '(.*)'|Selects all images with given repository (i.e. 'debian', 'debian:latest', 'debian:jessie') that are on local storage, for further inspection|
|When there are images with tags like '(.*)'|Uses parameter as a _regular expression_ and select all images on local storage which Repository/Tag Strings match it, for further inspection, i.e. 'web[0-9]'|
|When there are images tagged '(.*)'/|Selects image with exact matching tag, i.e. 'my_nginx:1.2.3.4' |

### Then

After selecting subsets of images with _When_, _Then_ tests for fields to be present (or not present). It internally makes an api call to `docker inspect` after finding out what fields to look for. Images where given patterns do NOT apply are collected and printed out in error message.

| Definition/Example | what it does |
| -----------| -----------|
|'(.*)' should be set|checks if given field is set (non-null, not empty if array or map), i.e. 'Author'|
|'(.*)' should not be set|checks if given image field is not set|
|'(.*)' should be '(.*)'|checks if image field is exact string, i.e. 'Author' should be 'me@me.com'|
|'(.*)' should not be '(.*)'|checks if image field is not exact string, i.e. 'Author' should not be 'me@me.com'|
|'(.*)' should be like '(.*)'|checks if image field matches regular expression, i.e. 'Author' should be like '.*@mycompany'|
|'(.*)' should not be like '(.*)'|checks if image field matches regular expression, i.e. 'Author' should not be like '.*@mycompany'|

This page describes step definitions for containers and images.

## Images

### Given

| Definition/Example | what it does |
| -----------| -----------|
|Given i pull 'debian'|Add tags latests, pulls the image :latest from docker index|
|Given i pull 'debian:jessie'|Pulls the image from docker index|

### When

All images on local docker storage can be tested, but one probably want to test all images at once, but only subsets. A _When_ matcher is needed to select images for further inspection.

| Definition/Example | what it does |
| -----------| -----------|
|When there are images|selects all images on local storage for further inspection|
|When there are images with repo 'debian'|Selects all images with repository 'debian', i.e. debian:latest, debian:jessie, that are on local storage, for further inspection|
|When there are images with tags like 'my_nginx'|Uses parameter as a _regular expression_ and select all images on local storage which Repository/Tag Strings match it, for further inspection, i.e. 'my_nginx:1.2.3.4' or 'my_nginx:latest'|
|When there are images tagged 'my_nginx:3.99'/|Selects image with exact matching tag.|

### Then

After selecting subsets of images with _When_, _Then_ tests for fields to be present (or not present). It internally makes a call to `docker inspect` after finding out what fields to look for. Images where given patterns do NOT apply are collected and printed out in error message.

| Definition/Example | what it does |
| -----------| -----------|
|'Author' should be set|checks if image field Author is set (non-null, not empty if array or map)|
|'Author' should not be set|checks if image field Author is not set|
|'Author' should be 'me'|checks if image field Author is exact string 'me'|
|'Author' should not be 'me'|checks if image field Author is not exact string 'me'|
|'Author' should be like '.*@mycompany'|checks if image field Author matches regular expression /.*@mycompany/|
|'Author' should not be like '.*@mycompany'|checks if image field Author does NOT match regular expression /.*@mycompany/|



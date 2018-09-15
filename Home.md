## Motivation

Provide a "template" / "infrastructure as code" for deploying HTTPS static websites to Google Cloud Compute Engine using CircleCI for continuous integration.

Intended for static websites that involve a build step, e.g. Jekyll, scss

Steps:
- website is written in markdown, scss, etc.
- build step (website is output into HTML and CSS files)

Idea is that all subsequent steps in the deployment are the same and follow those in this repo. Thus when creating a new website:

- take care of build step
- set config vars
- everything else is copied from this repo
- wiki should just document the build step and reference this repo's wiki for the rest

## Todo

- refactor common parts into own repo as much as possible (given circleCI doesn't support multiple repos using same `config.yml`
- make Gitlab version of this repo
- make Kubernetes version of this repo (CircleCI and Gitlab)
- use this repo in deployment of company website and personal homepage/blog
- remove redundant github pages wikis
- health checks
- document github pages wiki creation
- blog post on documentation (readme vs wiki vs readthedocs) and github pages wiki vs github repo wiki
- bash linter?
- add docs for Mac OS
- test docs on Mac OS and Linux
- complete this wiki
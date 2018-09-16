## Motivation

Template repository for static websites with a build step, e.g. Jekyll, with the following features in mind

- Repeatable, robust, and automated CD pipeline (CircleCI, Docker, GCP Compute Engine)
- Generic as possible
- HTTPS enabled (Let's Encrypt)
- Minimal financial cost

## Example usages

- [Personal homepage](https://guyrking.com)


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
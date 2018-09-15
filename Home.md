Welcome to the test-website wiki!

## Motivation

Provide a "template" / "infrastructure as code" for deploying static websites to Google Cloud Compute Engine using CircleCI for continuous integration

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

- custom 404, 403 pages
- update deprecated nginx SSL commands `2018/08/06 18:51:59 [warn] 20#20: the "ssl" directive is deprecated, use the "listen ... ssl" directive instead in /etc/nginx/conf.d/default.conf:17`
- shorthand for `export`?
- check if instance already exists, and handle case where it doesn't
- make config vars:
    - `gitlab.com`
    - `default.conf`
    - gitlab repo url
- refactor common parts into own repo as much as possible (given circleCI doesn't support multiple repos using same `config.yml`
- rename `get-nginx-config` to `create-nginx-config`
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
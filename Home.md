## Motivation

Template repository for static websites with a build step, e.g. Jekyll, with the following features in mind

- Repeatable, robust, and automated CD pipeline (CircleCI, Docker, GCP Compute Engine)
- Generic as possible
- HTTPS enabled (Let's Encrypt)
- Zero $

## Example usages

- [Personal homepage](https://guyrking.com)

## Issues

- If there are `n` repositories using `test-website` as a template, each change to a commonly used file in `test-website`, e.g. `.circleci/config.yml` needs to be repeated in each of the `n` repositories. [(CircleCI does not currently support shared configuration across multiple projects)](https://discuss.circleci.com/t/shared-configuration-across-multiple-projects/4451)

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
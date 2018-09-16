## Overview

- Git host (Github) integrated with CI provider (CircleCI)
- Changes in master branch in Git host automatically detected
- Changes trigger jobs in CI pipeline

#### CI pipeline

- Output static files (HTML, CSS, JS) from source
- Create web server configuration files (Nginx)
- Create SSL files (Let's Encrypt)
- Build container image from files (Docker)
- Save container image in container registry (GCP Container Registry)
- Create / update production VM instance (GCP Compute Engine) with container image in container registry

## Initial run

"first-time" steps, e.g.

- Assumes you already have a repo (with or without devops files) that you want to convert to this devops framework
- If the website repo already has a circleci integration, better to start a new repo git clone website repo with new name
- otherwise start adding devops files from this repo into the website repo
- for case where website repo already has devops and so new repo has been created
- after git clone, check builds ok locally and output is as expected
- setup new repo in github
- change git remote to point to new repo in github
- remove any devops files
- ensure names of 404 and 403 files are 404.html and 403.html
- push up
- add circleci integration
- get ssl files and get values
- set up in google cloud (create a project, and download service key)
- add circleci env variables
- copy over files from this repo into website repo remembering to update
- values in deploy.cfg, static in config.yml
- buid job in config.yml (build-website.sh)
- add ssh permission in circleci (same place as env vars) cat priv ssh key from local machine and paste with host equal to gitlab.com
- push changes up
- should build ok
- should see instance created with external IP address in gcloud console
- if you navigate to above IP, should see website after warning about https certificate not matching domain
- use static external IP instead of an ephemeral one
- check redirect and firewalls in gcp console!
- point domain to IP


- obtain SSL certificates
- purchase domain

## Subsequent runs

Merging to master branch deploys automatically to production
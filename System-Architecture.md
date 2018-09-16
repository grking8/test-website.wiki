![](https://drive.google.com/file/d/1MkivyEtgqWScj7gue5xoImuhiMVuTVJW/view)## Overview

insert image 

- website content is in form of static files
- files served by web server (nginx)
- static files and web server are containerised (Docker)
- Docker container's host is GCP instance (Compute Engine)

## Setup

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
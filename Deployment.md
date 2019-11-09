## Overview

- Git host (GitHub) integrated with CI provider (CircleCI)
- Changes in master branch in Git host trigger jobs in CI pipeline
- Automated SSL renewal

### CI pipeline

- Output static files (HTML, CSS, JS) from source
- Update SSL environment variables in CI (optional - see below)
- Create web server configuration files (Nginx)
- Create SSL files from SSL environment variables in CI (Let's Encrypt)
- Build container image from files (Docker)
- Save container image in container registry (GCP Container Registry)
- Create / update production VM instance (GCP Compute Engine) with container image in container registry

### Automated SSL renewal

- Optional "update SSL environment variables" stage only runs if pipeline is kicked off via CI schedule
- Works basically the same as [Download SSL files onto local machine](https://github.com/grking8/test-website/wiki/Common-Tasks#obtain-lets-encrypt-ssl-files-on-local-machine) except uses HTTP-01 rather than DNS-01 challenge
- SSL environment variables in CI updated via CI provider API
    

## Initial run

### Prerequisites

- Local copy of this repository
- A domain `<domain-name>`, e.g. `example.com`
- Access to DNS settings for `<domain-name>`
- An empty GitHub repository
- GCP project and service key; if you don't have one:
    - [Create a Google Cloud service account](https://cloud.google.com/docs/authentication/getting-started) as per "Creating a service account" section
    - Encode the contents of the JSON file downloaded in the step above `cat path/to/json | base64 | tr -d "\n"`
- A CircleCI API token (to set environment variables as per `env-vars.json`)


### Steps

- [Download SSL files onto local machine](https://github.com/grking8/test-website/wiki/Common-Tasks#obtain-lets-encrypt-ssl-files-on-local-machine)
- [Update SSL environment variables in CI](https://github.com/grking8/test-website/wiki/Common-Tasks#set--update-ssl-values-in-circleci)
- Configure deployment by setting values in `deployment.yml`
- Set environment variables in CircleCI web UI:
    - To bootstrap the repository:
        - `BOOTSTRAP_REPO`
        - `BOOTSTRAP_REPO_DOMAIN`
        - `BOOTSTRAP_REPO_URL`
    - To protect sensitive information
        - `CIRCLECI_API_TOKEN`
        - `EXTERNAL_GITHOST_SSH_FINGERPRINT` (if required by the Git host provider of the "bootstrap" repository)
        - `GCP_SERVICE_KEY`
- Set `paths` in `persist_to_workspace` in jobs in `.circleci/config.yml`:
    - `bootstrap/${BOOTSTRAP_REPO}` for `bootstrap` job
    - `$STATIC_DIR` for `build` job

as [CircleCI does not support environment variable interpolation in `persist_to_workspace`](https://stackoverflow.com/questions/52258589/use-environment-variable-directly-in-circleci-steps)
- [Enable CircleCI job to commit and push](https://support.circleci.com/hc/en-us/articles/360018860473-How-to-push-a-commit-back-to-the-same-repository-as-part-of-the-CircleCI-job) to `test-website` by going to `https://circleci.com/gh/grking8/test-website/edit#checkout` and clicking "Authorize with GitHub" then "Add user key"
- Push local copy of the repository to GitHub
- Check jobs in CircleCI
- Check VM instance created in GCP with correct firewalls (allow HTTP and HTTPS traffic)
- Navigate to the VM instance's external IP address and check the content and HTTPS redirection (ignore warning about SSL certificate not matching)
- In GCP convert VM instance's external IP address from ephemeral to static
- Point `<domain-name>` to VM instance's static external IP address
- Navigate to `<domain-name>` (SSL warning should be gone) and check site content and HTTPS redirection
- Setup schedule in CI pipeline via cron schedule in `config.yml` for automated SSL renewal, e.g. once a month

## Subsequent runs

- Updates to master branch in GitHub should deploy automatically to production
- SSL certificates should auto-renew before expiry
## Overview

- Git host (Github) integrated with CI provider (CircleCI)
- Changes in master branch in Git host trigger jobs in CI pipeline

#### CI pipeline

- Output static files (HTML, CSS, JS) from source
- Create web server configuration files (Nginx)
- Create SSL files (Let's Encrypt)
- Build container image from files (Docker)
- Save container image in container registry (GCP Container Registry)
- Create / update production VM instance (GCP Compute Engine) with container image in container registry

## Initial run

### Prerequisites

- Local copy of this repository
- A domain `<domain-name>`, e.g. `example.com`
- Access to DNS settings for `<domain-name>`
- An empty Github repository linked to CircleCI
- GCP project and service key

### Steps

- [Obtain SSL files](https://github.com/family-guy/test-website/wiki/Common-Tasks#obtain--renew-ssl-certificate)
- Set values in `deploy.cfg`
- Add environment variables in CircleCI
    - `GCP_SERVICE_KEY`
    - `EXTERNAL_GITHOST_SSH_FINGERPRINT`
- Add SSH permission in CircleCI (same place as adding environment variables)
- Push local copy of the repository to Github
- Check jobs in CircleCI
- Check VM instance created in GCP with correct firewalls (allow HTTP and HTTPS traffic)
- Navigate to the VM instance's external IP address and check the content and HTTPS redirection (ignore warning about SSL certificate not matching)
- In GCP convert VM instance's external IP address from ephemeral to static
- Point `<domain-name>` to VM instance's static external IP address
- Navigate to `<domain-name>` (SSL warning should be gone) and check site content and HTTPS redirection

## Subsequent runs

Updates to master branch in Github should deploy automatically to production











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
- Works basically the same as [Obtain SSL files](https://gitlab.com/zorncapital-experiments/test-website/wikis/common-tasks#obtain-renew-ssl-certificate) except uses HTTP-01 rather than DNS-01 challenge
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
- 


### Steps

- [Download SSL files onto local machine](https://gitlab.com/zorncapital-experiments/test-website/wikis/common-tasks#obtain-lets-encrypt-ssl-files-on-local-machine)
- [Update SSL environment variables in CI](https://gitlab.com/zorncapital-experiments/test-website/wikis/common-tasks#set-update-ssl-values-in-gitlab)
- Update values in `env-vars.json`
- Add environment variable `GCP_SERVICE_KEY` in CircleCI
- Push local copy of the repository to GitHub
- Check jobs in CircleCI
- Check VM instance created in GCP with correct firewalls (allow HTTP and HTTPS traffic)
- Navigate to the VM instance's external IP address and check the content and HTTPS redirection (ignore warning about SSL certificate not matching)
- In GCP convert VM instance's external IP address from ephemeral to static
- Point `<domain-name>` to VM instance's static external IP address
- Navigate to `<domain-name>` (SSL warning should be gone) and check site content and HTTPS redirection
- Setup schedule in CI pipeline via cron schedule in `config.yml` for automated SSL renewal, e.g. once a month

## Subsequent runs

- Updates to master branch in Github should deploy automatically to production
- SSL certificates should auto-renew before expiry
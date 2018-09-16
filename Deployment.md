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
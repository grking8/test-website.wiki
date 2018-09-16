## Overview

- Git host (Github) integrated with CI provider (CircleCI)
- Changes in master branch in Git host automatically detected; changes trigger jobs in CI pipeline

#### Jobs in CI pipeline

- Build source code and output static files (HTML, CSS, JS) for deployment
- Create web server configuration files (Nginx) and SSL files (Let's Encrypt)
- Build container (Docker) image; store image in container registry (GCP Container Registry)
- Create or update VM instance (GCP Compute Engine) with container image in container registry

## Initial deployment

## Subsequent deployments
## Overview

- Git host (Github) integrated with CI provider (CircleCI)
- Changes in master branch in Git host automatically detected; changes trigger jobs in CI pipeline

#### CI pipeline

- Build source code and output static files (HTML, CSS, JS) for deployment
- Create web server configuration files (Nginx)
- Create SSL files (Let's Encrypt)
- Build container image (Docker)
- Save container image in container registry (GCP Container Registry)
- Create / update production VM instance (GCP Compute Engine) with container image in container registry

## Initial deployment

## Subsequent deployments
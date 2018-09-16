## Overview

- Git host (Github) integrated with CI provider (CircleCI)
- Changes in master branch in Git host automatically detected
- Changes trigger jobs in CI pipeline

#### CI pipeline

- Output static files (HTML, CSS, JS) from source code
- Create web server configuration files (Nginx)
- Create SSL files (Let's Encrypt)
- Build container image from above files (Docker)
- Save container image in container registry (GCP Container Registry)
- Create / update production VM instance (GCP Compute Engine) with container image in container registry

## Initial run

## Subsequent runs
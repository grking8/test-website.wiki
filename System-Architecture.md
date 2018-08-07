## Overview

insert image 

- website content is in form of static files
- files served by web server (nginx)
- static files and web server are containerised (Docker)
- Docker container's host is GCP instance (Compute Engine)

## Setup

"first-time" steps, e.g.

- point domain to IP
- use static external IP instead of an ephemeral one
- obtain SSL certificates
- purchase domain
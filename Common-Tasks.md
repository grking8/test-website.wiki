## Renew SSL certificates

### A. Obtain new SSL certificates

#### Prerequisites

- `certbot` command line tool
- A domain `<domain-name>`, e.g. `example.com`
- Configuration access to DNS settings for `<domain-name>`

#### Steps

- `cd` into directory where the certificates are to be output
- Set the directory for `certbot` output, `export CERTBOT_DIR=<certbot-dir>`
- `certbot -d <domain-name> --manual --logs-dir $CERTBOT_DIR --config-dir $CERTBOT_DIR --work-dir $CERTBOT_DIR --preferred-challenges dns certonly`


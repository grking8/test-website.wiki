## Obtain / renew SSL certificate

### A. Get (new) SSL files

#### Prerequisites

- `certbot` command line tool
- A domain `<domain-name>`, e.g. `example.com`
- Configuration access to DNS settings for `<domain-name>`
- A Github repository `<gh-repo>` linked to CircleCI

#### Steps

- `cd` into directory where the certificates are to be output
- Set the directory for `certbot` output `export CERTBOT_DIR=<certbot-dir>`
- `certbot -d <domain-name> --manual --logs-dir $CERTBOT_DIR --config-dir $CERTBOT_DIR --work-dir $CERTBOT_DIR --preferred-challenges dns certonly`
- You will be instructed to deploy a DNS text record
```
Please deploy a DNS TXT record under the name
_acme-challenge.<domain-name> with the following value:

<value>

Before continuing, verify the record is deployed.
-------------------------------------------------------------------------------
Press Enter to Continue
```
- Go into the DNS configuration of your domain registrar and create a new record
    - Type: `TXT`
    - Name: `_acme-challenge`
    - Value: `<value>`
- Verify the record has been added `dig -t txt _acme-challenge.<domain-name>` (in the answer section, look for something like below)
```
;; ANSWER SECTION:
_acme-challenge.<domain-name>. 300 IN	TXT	<value>
```
- Press `Enter`
- If successful, you will see something like
```
 - Congratulations! Your certificate and chain have been saved at:
   /path/to/certbot-dir/live/<domain-name>/fullchain.pem
   Your key file has been saved at:
   /path/to/certbot-dir/live/<domain-name>/privkey.pem
```
where `fullchain.pem` is the SSL certificate file and `privkey.pem` the SSL private key file

### B. Set / update SSL values in CircleCI

- `cd /path/to/certbot-dir/live/<domain-name>`
- `cat fullchain.pem | base64 | tr -d '\n'`
- Copy shell output
- Go to `https://circleci.com/gh/<gh-username>/<gh-repo>/edit#env-vars`
- If variable `SSL_CERTIFICATE` exists, delete it
- Add variable `SSL_CERTIFICATE` and paste value
- `cat privkey.pem | base64 | tr -d '\n'`
- Copy shell output
- Go to `https://circleci.com/gh/<gh-username>/<gh-repo>/edit#env-vars`
- If variable `SSL_PRIVATE_KEY` exists, delete it
- Add variable `SSL_PRIVATE_KEY` and paste value

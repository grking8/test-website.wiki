Follow the steps in [deployment](https://github.com/grking8/test-website/wiki/Deployment), making changes for the "Output static files (HTML, CSS, JS) from source" step by updating:

- Docker image in `build` stage in `.circleci/config.yml`
- `deploy-scripts/build-website.sh`
- If there is a custom 40x page, name it `40x.html`
- "local development" docs
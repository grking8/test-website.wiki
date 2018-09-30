Essentially, setting up a CD pipeline in `<new-repo>` using `test-website` as a template involves following the same steps as for `test-website`.

There are, however, a few additional steps

- Remove any existing deployment code in `<new-repo>`
- Copy from `test-website` to `<new-repo>`
    - `.circleci/`
    - `Dockerfile`
    - `deploy-scripts/`
    - `deploy.cfg`
- Update `STATIC_DIR` in `deploy.cfg`
- Update as per `<new-repo>` build (command that outputs HTML, CSS, JS files)
    - `deploy-scripts/build-website.sh`
    - `.circleci/config.yml`
        - `build['docker]['image']`
        - `build['steps']['persist_to_workspace']` as per `STATIC_DIR` in `deploy.cfg`
        - environment variables in `build['steps']['run']['environment']`
- If there is a custom 40x page, name it `40x.html`
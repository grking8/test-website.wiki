## Summary

- insert image
- local copy of repo pushed up to git host (that supports CircleCI)
- triggers build in CircleCI (HTML and CSS files output on build server)
- Docker image of website is built and pushed up to Google Container Registry
- GCP instance is "updated", i.e. instance pulls new image from GCR and updates Docker container



## Detail

- create feature branch
- push feature branch up
- check feature branch builds successfully in CircleCI
- create MR in git host
- review MR
- merge MR into master
- wait for CI/CD pipelines
- check production website (if error rollback??)
- delete feature branch in git host and locally

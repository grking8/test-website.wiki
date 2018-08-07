Welcome to the test-website wiki!

## Motivation

Provide a "template" / "infrastructure as code" solution for deploying static websites to Google Cloud Compute Engine using CircleCI for continuous integration

Intended for static websites that involve a build step, e.g. Jekyll, scss
Steps:
- website is written in markdown, scss, etc.
- build step (website is output into HTML and CSS files)

Idea is that all subsequent steps in the deployment are the same and follow those in this repo. Thus when creating a new website:

- take care of build step
- set config vars
- everything else is copied from this repo
- wiki should just document the build step and reference this repo's wiki for the rest

## TODO


# CI/CD Final Project: OpenShift & GitHub Actions Pipeline

This repository contains the final project implementation for the CI/CD course. 
It features a complete continuous integration and continuous delivery pipeline built using **GitHub Actions** for automated linting/testing and **Tekton / OpenShift Pipelines** for cloud-native deployment.

## Features
- **Linting:** Configured with `flake8` to enforce Python code quality standards.
- **Automated Testing:** Unit test suite execution powered by `nosetests`.
- **OpenShift Automation:** Custom Tekton tasks for workspace cleanup, building, and running tests within Red Hat OpenShift.

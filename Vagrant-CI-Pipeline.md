# Vagrant CI Pipeline

## Overview

The Vagrant CI Pipeline automates the validation of Vagrant configurations, ensuring that Vagrantfiles meet specified criteria before deployment.

## Pipeline Configuration

- **Name:** validate-vagrant
- **Runs On:** ubuntu-22.04

The pipeline is triggered on pull requests with changes in the following paths:

- `.github/workflows/vagrant-ci-pipeline.yml` (CI pipeline configuration)
- `configs/vagrant/` and its subdirectories (Vagrant configuration files)
- `Vagrantfile`

### Pipeline Steps:

1. **Import source code:** Retrieves the source code from the branch that triggered the push. The action used is `actions/checkout@v3`
2. **Install Vagrant:** Ensures the system has the required version of Vagrant using `apt-get`
3. **Vagrant version used:** Displays the installed Vagrant version by `vagrant -v`
4. **Validate Vagrant file:** Checks the syntax and validity of the Vagrantfile by using `vagrant validate`
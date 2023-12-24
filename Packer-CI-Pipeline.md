# Packer CI Pipeline

## Overview

The Packer CI Pipeline automates the validation of Packer configurations, ensuring that Packer templates adhere to syntax requirements and are valid before deployment.

## Pipeline Configuration

- **Name:** validate-packer
- **Runs On:** ubuntu-22.04

The pipeline is triggered on pull requests with changes in the following paths:

- `.github/workflows/packer-ci-pipeline.yml` (CI pipeline configuration)
- `configs/packer/` and its subdirectories (Packer configuration files)
- `packer.json`

## Steps:

1. **Import source code:** Retrieves the source code from the branch that triggered the push.
2. **Set up Packer:** Configures the environment with the latest version of Packer.
3. **Packer version used:** Displays the Packer version.
4. **Validate Packer syntax:** Checks the syntax of the Packer configuration.
5. **Add Plugins:** Installs necessary plugins, including VirtualBox and Ansible.
6. **Validate Packer file:** Validates the entire Packer configuration.

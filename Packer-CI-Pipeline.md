## Description

This CI pipeline automates the validation of Packer configurations.

## Jobs

### Validate

- **Name:** validate-packer
- **Runs On:** ubuntu-22.04
- **Steps:**
  1. Import source code
  2. Set up Packer
  3. Packer version used
  4. Validate Packer syntax
  5. Add Plugins
  6. Validate Packer file
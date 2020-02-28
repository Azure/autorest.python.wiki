# Once: Requirement

Python 3.6 is required to run this new autorest. You can install it using apt-get/yum on Linux, Homebrew on mac, or Windows Store or Python.org on Windows

## Install autorest v3

- npm install -g autorest

# Generate

It's actually as usual, expect the main cmd line must starts with "autorest-beta". You must pass `--use` to the tgz file. current one at time of this article is:

> `--use=autorest/python@5.0.0-dev.20200227.1`

Example:
autorest-beta --use=autorest/python@5.0.0-dev.20200227.1 https://raw.githubusercontent.com/Azure/azure-sdk-for-python/master/sdk/storage/azure-storage-blob/swagger/README.md

# Mgmt

If management, you still to install azure-mgmt-core from source, since it's not on PyPI yet
pip install git+https://github.com/Azure/azure-sdk-for-python@azure_mgmt_core#subdirectory=sdk/core/azure-mgmt-core&egg=azure-mgmt-core
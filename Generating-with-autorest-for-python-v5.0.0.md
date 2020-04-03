# Once: Requirement

Python 3.6 is required to run this new autorest. You can install it using apt-get/yum on Linux, Homebrew on mac, or Windows Store or Python.org on Windows

## Install autorest v3

- npm install -g autorest

# Generate

Make sure to do an "autorest --reset" if you don't have a core v3 >= 3.0.6258

You can find the latest release [here](https://github.com/Azure/autorest.python/releases).

You must pass `--use` to the tgz file. current one at time of this article is:

> `--use=@autorest/python@5.0.0-dev.20200326.1`

Example:
autorest --use=@autorest/python@5.0.0-dev.20200326.1 https://raw.githubusercontent.com/Azure/azure-sdk-for-python/master/sdk/storage/azure-storage-blob/swagger/README.md

# Mgmt

If management, you still to install azure-mgmt-core from source, since it's not on PyPI yet
pip install git+https://github.com/Azure/azure-sdk-for-python@azure_mgmt_core#subdirectory=sdk/core/azure-mgmt-core&egg=azure-mgmt-core
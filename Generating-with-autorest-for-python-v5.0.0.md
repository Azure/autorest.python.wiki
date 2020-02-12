# Once: Requirement

Python 3.6 is required to run this new autorest. You can install it using apt-get/yum on Linux, Homebrew on mac, or Windows Store or Python.org on Windows

## Install autorest-beta

- npm install -g "@autorest/autorest"

# Generate

It's actually as usual, expect the main cmd line must starts with "autorest-beta". You must pass `--use` to the tgz file. current one at time of this article is:

> `--use=https://github.com/Azure/autorest.python/releases/download/v5.0.0-dev.20200211.1/autorest-python-5.0.0-dev.20200211.1.tgz`

Example:
autorest-beta --use=https://github.com/Azure/autorest.python/releases/download/v5.0.0-dev.20200211.1/autorest-python-5.0.0-dev.20200211.1.tgz https://raw.githubusercontent.com/Azure/azure-sdk-for-python/master/sdk/storage/azure-storage-blob/swagger/README.md
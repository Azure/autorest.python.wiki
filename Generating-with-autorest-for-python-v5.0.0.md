# Once: Requirement

Python 3.6 or later is required to run this new autorest. You can install it using apt-get/yum on Linux, Homebrew on mac, or Windows Store or Python.org on Windows

## Install autorest v3

- npm install -g autorest

# Generate

Make sure to do an "autorest --reset" if you don't have a core v3 >= 3.0.6258

You can find the latest release [here](https://github.com/Azure/autorest.python/releases).


Example:
> `autorest --v3 --python https://raw.githubusercontent.com/Azure/azure-sdk-for-python/master/sdk/storage/azure-storage-blob/swagger/README.md`


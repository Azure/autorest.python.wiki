1. Clone the autorestv3 branch of the autorest.python repo. Have the root of autorest.python be on the same level as your azure-sdk-for-python clone
2. Specify --multiapi in your autorest command and make sure to pass the path to your local autorest.python repo to the use flag. i.e. 
```
autorest-beta <path to your readme> --use=. --multiapi (multiapi can be set in your readme as well)
```
3. From the root of your autorest.python repo, call
```
python -m autorest.multiapi.__init__ <name-of-your-package, i.e. azure-mgmt-storage>
```
4. The multiapi client should show up in your local azure-sdk-for-python repo. I.e., if you're generating a multiapi client for azure-mgmt-storage, you should see the multiapiclient at azure-sdk-for-python/sdk/storage/azure-mgmt-storage/azure/mgmt/storage/_storage_management_client.py
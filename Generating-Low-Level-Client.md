# Generating **Provisional** Low-Level Clients

DISCLAIMER: All of the flags mentioned here, and the code generated with these flags are marked as **provisional**,
meaning they are subject to change.

## 1. Make sure you have version 5.9.0+ of autorest.python

You want to clone [this repo](https://github.com/Azure/autorest.python) and checkout branch `prepare_request`.

## 2. Set Up Your Configuration File

Set up your configuration file how you would normally. Then, you will add a selection of the following files, based off of the type of client you want.

**All Of The Flags That Work With Current AutoRest Should Still Work Here. See existing flags [here](https://github.com/Azure/autorest/blob/master/docs/generate/flags.md).**

### Generate a Low Level Client

Add the following flag to your config file:

```yaml
low-level-client: true
```

The flag `low-level-client` will make it so there is no convenience layer, no models, and only a client with the method `send_request`,
and request builders that you can use to create requests to pass to `send_request`

If you don't want a bare-bones Low Level Client, but you do want your generated code to be less fancy than what AutoRest currently generates,
you can pick and choose from the following flags to add to your config.

| Flag | Description
|------------------|------------
|`—-show-models`| Possible values are `msrest` or `False` Whether you want a model layer or not. Defaults to `msrest` for current AutoRest and `False` for low level clients
|`builders-visibility` | Possible values are `public`, `hidden`, and `embedded`. How visible you want your request builders to be. With `public`, you get a public `rest` layer with your request builders. With `private`, you still get a separate layer with your request builders, but it is hidden. Finally, with `embedded`, you get the builders embedded in your operations files. Defaults to `embedded` for current AutoRest and `public` for low level clients.
|`show-operations` | Whether you want a convenience operations layer on top of the request builders, or not. Defaults to `True` for current AutoRest and `False` for low level clients
|`show-send-request` | Whether you want the `send_request` method on your client to be public or not. Defaults to `False` for current AutoRest and `True` for low level clients
|`only-path-and-body-parameters-positional` | Whether you want to make all non-path and non-body parameters in your methods keyword-only. Defaults to `False` for current AutoRest and `True` for low level clients


## 3. Generate

Generating should be exactly the same, just make sure your autorest.python version is `5.9.0+`. Additionally, make note the code you generate with these **provisional** flags is **provisional** as well, and that the generated code requires `azure-core` version `1.16.0`+ to run.
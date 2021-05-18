# Generating Low-Level Clients

## 1. Clone the repo

You want to clone [this repo](https://github.com/Azure/autorest.python) and checkout branch `prepare_request`.

## 2. Set Up Your Configuration File

Set up your configuration file how you would normally. Then, you will add a selection of the following files, based off of the type of client you want.

**All Of The Flags That Work With Current AutoRest Should Still Work Here. See existing flags [here](https://github.com/Azure/autorest/blob/master/docs/generate/flags.md).**

### Generate a Low Level Client

Add the following flags to your config file:

```yaml
low-level-client: true
vendor: true
```

The flag `low-level-client` will make it so there is no convenience layer, no models, and only a client with the method `send_request`,
and request builders that you can use to create requests to pass to `send_request`

### OR: Generate a Normal AutoRest Client, With Some Modifications

If you don't want a bare-bones Low Level Client, but you do want your generated code to be less fancy than what AutoRest currently generates,
you can pick and choose from the following flags to add to your config.

| Flag | Description
|------------------|-------------
|`vendor`| This flag is needed if you want to add request builders to your client
|`no-models`| Use if you don't want any models to be generated
|`rest-layer` | Use to add request builders to your generated code. Make sure you include `vendor: true` in your config file as well
|`no-operations` | Use this if you want to get rid of operations in the convenience layer
|`only-path-parameters-positional` | Use this if you want to make all non-path parameters to your convience layer operations be kwargs

## 3. Generate

Generating should be exactly the same, you just need to pass `--use-{path to your local autorest.python clone}` on the command line.
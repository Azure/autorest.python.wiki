## Setting up dev environment
1. Clone the autorestv3 branch of autorest.python
```
git clone --single-branch --branch autorestv3 https://github.com/Azure/autorest.python.git
```
2. Go to the root of the installed autorest.python repo and run `npm install`. This should generate a virtual environment with name `venv` at the root, which is essential for generating tests and making code changes.

## Debugging
See https://github.com/Azure/autorest.python/wiki/Autorest-v3-based-generator-cheatsheet#vscode-debug

## Testing
### Generating test swaggers
1. Activate your `venv`
2. Call `inv regenerate` from the repo root if you want to regenerate all of the test server [swaggers](https://github.com/Azure/autorest.testserver/tree/master/swagger)
3. To generate a specific test server swagger, say [BodyComplex](https://github.com/Azure/autorest.testserver/blob/master/swagger/body-complex.json), call
`inv regenerate --swagger-name bodycomplex`

For a complete mapping of swagger names to autorest test server swaggers, see the various [mappings](https://github.com/Azure/autorest.python/blob/7dd9c3705db9f32d9f213beafd1ce626fc32685f/tasks.py#L27)

### Testing your generated code
1. Recommend making two separate testing environments, one for vanilla tests and one for azure tests
2. Install the requirements.txt for [azure](https://github.com/Azure/autorest.python/blob/autorestv3/test/azure/requirements.txt) and [vanilla](https://github.com/Azure/autorest.python/blob/autorestv3/test/vanilla/requirements.txt) in your respective virtual environments
3. Run pytest from either test/azure or test/vanilla in your repo
# Contributing to autorest.python

First off, we want to thank all of the `autorest.python` contributors. We are an open-source project, so all are welcome to contribute, and we greatly appreciate the help we receive from contributors!

In this doc, we outline all the steps needed to create a PR and contribute to this repo

1. [Cloning and Setting Up the Repo](#cloning-and-setting-up-the-repo)
2. [Writing Code](#writing-code)
2. [Generating AutoRest with your code changes](#generating-autorest-with-your-code-changes)
3. [Testing your generated code](#testing-your-generated-code)
4. [Making your PR](#making-your-pr)

## Cloning and Setting Up the Repo

1. Run `npm install -g autorest` to install autorest on your computer if you don't have it.
2. Make sure your Python version is `3.6` and above.
3. Clone our [`autorest.python`][autorest_python_repo] repo. You may choose to fork the `autorest.python` repo and clone your fork instead. Our default branch, and the branch that contains the code we publish is `autorestv3`.
4. Run `npm install` at the root of your cloned repo.
5. Activate the virtual environment `venv` that the previous step created at the root of your repo. This virtual environment has all of the dependencies needed
to write and generate code in the repo code.

## Writing Code

1. Make sure the `venv` virtual environment is activated
2. Create your own feature branch from the default `autorestv3` branch and put all of your code in here.
3. There are 6 submodules in the autorest folder. However, you are almost guaranteed to be writing code in the [`codegen`][codegen] submodule. This handles all of the code
that generates an SDK. There is a small chance you may be also writing code in the [`multiapi`][multiapi] submodule, which handles the multiapiscript we run to generate
a MultiApi SDK.
4. Make sure all of the new files you add have the [Microsoft MIT license header][license_header]

## Generating AutoRest with your code changes

You have a couple options when generating code. We use the [`invoke`](https://github.com/pyinvoke/invoke) library to generate

| Command      | Output Description                    |  Output Folder
| ----------- | ------------------------------- | -------------------------------
| `inv regenerate` | Regenerates all test swaggers with both our legacy (current published) generator and our low level generator. | All of the `Expected/AcceptanceTests` folders in the test folder. For example: Vanilla low level generates in [`test/vanilla/llc/Expected/AcceptanceTests`][vanilla_llc_generated]
| `inv regenerate-legacy`   | Regenerate all of the test swaggers with our legacy (current published) generator. | [`test/azure/legacy/Expected/AcceptanceTests`][azure_legacy_generated], [`test/vanilla/legacy/Expected/AcceptanceTests`][vanilla_legacy_generated] and [`test/multiapi/Expected/AcceptanceTests`][multiapi_generated]
| `inv regenerate-llc`   | Regenerate all of the test swaggers with our LLC generation |  [`test/azure/llc/Expected/AcceptanceTests`][azure_llc_generated], [`test/vanilla/llc/Expected/AcceptanceTests`][vanilla_llc_generated]
| `inv regenerate-vanilla`   | Regenerate all [vanilla swaggers][vanilla_swaggers]. You can also add `-legacy` or `-llc` to the command to only generate with a specific generator | [`test/vanilla/legacy/Expected/AcceptanceTests`][vanilla_legacy_generated] and [`test/vanilla/llc/ExpectedAcceptanceTests`][vanilla_llc_generated].
| `inv regenerate-azure`   | Regenerate all [azure swaggers][azure_swaggers]. You can also add `-legacy` or `-llc` to the command to only generate with a specific generator | [`test/azure/legacy/Expected/AcceptanceTests`][azure_legacy_generated] and [`test/azure/llc/ExpectedAcceptanceTests`][azure_llc_generated]
| `inv regenerate-azure-arm`   | Regenerate all [azure-arm swaggers][azure_arm_swaggers]. You can also add `-legacy` or `-llc` to the command to only generate with a specific generator |  [`test/azure/legacy/Expected/AcceptanceTests`][azure_legacy_generated] and [`test/azure/llc/ExpectedAcceptanceTests`][azure_llc_generated]

### Debugging Generation

These flags can also be added to your command for debugging and more specialized generation
| Flag      | Output                     |
| ----------- | ------------------------------- |
| `--swagger-name={}` | Regenerate only a specific swagger. For example, if you only want to generate the `BodyComplex` swagger, include `--swagger-name=BodyComplex` to your command line |
| `--debug` | Debug your generation. **If debugging in `VSCode`**, add [this][[generation_debug_configuration]] to your launch configuration first|

## Testing your generated code

You can find all of our tests of the generated code in folders that start with `Acceptance`.

| Test Type      | Folder                     |
| ----------- | ------------------------------- |
| Vanilla Legacy | [`test/vanilla/legacy/AcceptanceTests`][vanilla_legacy_tests] |
| Vanilla Low Level | [`test/vanilla/llc/AcceptanceTests`][vanilla_llc_tests] |
| Azure Legacy | [`test/azure/legacy/AcceptanceTests`][azure_legacy_tests] |
| Azure Low Level | [`test/azure/llc/AcceptanceTests`][azure_llc_tests] |
| Multiapi | [`test/multiapi/AcceptanceTests`][multiapi_tests] |

### Writing your Tests

1. If adding a new test file, make sure you mark it with the [Microsoft MIT license header][license_header]
2. In vast majority of cases, if you are adding a test, you will need to add it's async counterpart as well. Sync tests reside at the root of the `AcceptanceTests` folder, whil
async tests reside in `AcceptanceTests/asynctests`
3. Use [fixtures][fixtures] where possible to decompose and organize your test work

### Running your Tests

1. Create and activate a virtual environment inside every test folder. For example, create virtual environment `vanilla_legacy_test_venv` in [`test/vanilla/legacy`][vanilla_legacy_folder]
2. `pip install -r requirements.txt` to get all of the specific requirements for that test folder
3. Run with [`pytest`][pytest]
4. You can also debug with your editor of choice. Just make sure your python interpreter is the virtual environment you created in step 1

## Making your PR

1. Run `pylint autorest` and `mypy autorest` from the root folder, to make sure your code is linted and typed well
2. Run `inv regenerate` again to make sure all of the test swaggers are regenerated with your fix
3. Run the tests in our various test folders
4. If your change is a bug fix / new feature, add it to the [Changelog][changelog]. Please include the PR number in your description, and make sure the [min version table][min_version_table] is present. Additionally, tag yourself as fixing this issue! You deserve all the credit!
5. If you have to bump any of the dependencies of the generator or the generated code, please edit the [min version table][min_version_table], and the [Minimum Dependencies of Your Client][min_deps_client] documentation
6. Push to either `autorest.python` or your fork of `autorest.python` and create your PR! Tag @iscai-msft, @lmazuel, and / or @msyyc for review
7. Once pushed, our CI will start running. If you have to make any changes to fix the CI or because of PR comments, make sure you repeat steps 1-3 before pushing you changes.

And on a final note, thank you so much again for your contribution! It really means a lot to us!

<!--LINKS-->
[autorest_python_repo]: https://github.com/Azure/autorest.python/tree/autorestv3
[codegen]: https://github.com/Azure/autorest.python/tree/autorestv3/autorest/codegen
[multiapi]: https://github.com/Azure/autorest.python/tree/autorestv3/autorest/multiapi
[invoke]: https://github.com/pyinvoke/invoke
[vanilla_swaggers]: https://github.com/Azure/autorest.python/blob/autorestv3/tasks.py#L33
[azure_swaggers]: https://github.com/Azure/autorest.python/blob/autorestv3/tasks.py#L79
[azure_arm_swaggers]: https://github.com/Azure/autorest.python/blob/autorestv3/tasks.py#L91
[generation_debug_configuration]: https://github.com/Azure/autorest.python/wiki/Autorest-v3-based-generator-cheatsheet#vscode-debug
[vanilla_llc_generated]: https://github.com/Azure/autorest.python/tree/autorestv3/test/vanilla/low-level/Expected/AcceptanceTests
[vanilla_legacy_generated]: https://github.com/Azure/autorest.python/tree/autorestv3/test/vanilla/legacy/Expected/AcceptanceTests
[azure_llc_generated]: https://github.com/Azure/autorest.python/tree/autorestv3/test/azure/low-level/Expected/AcceptanceTests
[azure_legacy_generated]: https://github.com/Azure/autorest.python/tree/autorestv3/test/azure/legacy/Expected/AcceptanceTests
[multiapi_generated]: https://github.com/Azure/autorest.python/tree/autorestv3/test/multiapi/Expected/AcceptanceTests
[license_header]: https://github.com/Azure/autorest.python/blob/autorestv3/autorest/codegen/models/__init__.py#L1
[vanilla_legacy_tests]: https://github.com/Azure/autorest.python/tree/autorestv3/test/vanilla/legacy/AcceptanceTests
[vanilla_llc_tests]: https://github.com/Azure/autorest.python/tree/autorestv3/test/vanilla/llc/AcceptanceTests
[azure_legacy_tests]: https://github.com/Azure/autorest.python/tree/autorestv3/test/azure/legacy/AcceptanceTests
[azure_llc_tests]: https://github.com/Azure/autorest.python/tree/autorestv3/test/azure/llc/AcceptanceTests
[multiapi_tests]: https://github.com/Azure/autorest.python/tree/autorestv3/test/multiapi/AcceptanceTests
[vanilla_legacy_folder]: https://github.com/Azure/autorest.python/tree/autorestv3/test/vanilla/legacy
[pytest]: https://docs.pytest.org/en/6.2.x/contents.html
[fixtures]: https://docs.pytest.org/en/6.2.x/fixture.html
[changelog]: https://github.com/Azure/autorest.python/blob/autorestv3/ChangeLog.md
[min_version_table]: https://github.com/Azure/autorest.python/blob/autorestv3/ChangeLog.md#2021-xx-xx---590
[min_deps_client]: https://github.com/Azure/autorest.python/blob/autorestv3/docs/client/initializing.md#minimum-dependencies-of-your-client
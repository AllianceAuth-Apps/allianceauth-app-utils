# Test app for allianceauth-app-utils

This folder holds everything needed to run the tests of [allianceauth-app-utils](../README.md). It is not part of the published package.

`app_utils` is a library without Django settings or test cases of its own. To test it, we need a Django project with Alliance Auth installed and an app that the tests can live in. That is what this folder provides.

## Contents

| Path | Purpose |
| --- | --- |
| `utils_test_app/` | Minimal Django app that contains the tests (`utils_test_app/tests/`) |
| `testauth/` | Alliance Auth test project. Its settings come in two versions: `settings_aa4` (Alliance Auth 4 / Django 4.2) and `settings_aa5` (Alliance Auth 5 / Django 5.2) |
| `testsite/` | Minimal settings used by Sphinx to build the API docs |
| `runtests.py` | Runs the Django test runner with the settings in `DJANGO_SETTINGS_MODULE` |
| `pyproject.toml` | Makes `utils_test_app` installable, e.g. into a local Alliance Auth dev installation |

## Prerequisites

The tests need a Redis server on `localhost:6379`. They use it as Django cache.

The database is SQLite, so no database server is needed.

## Running the tests with tox

This is the recommended way and the same as CI. Run tox from the project root, not from this folder:

```sh
tox -l                     # list all environments
tox -e py312-django52      # run the tests with Python 3.12 and Alliance Auth 5
tox -e docs                # build the docs
```

The tests run inside this folder, so the coverage report (`coverage.xml`) ends up here.

## Running the tests in a local Alliance Auth installation

To run the tests from an Alliance Auth dev installation (e.g. `myauth`), install both packages into its virtual environment:

```sh
pip install -e path/to/allianceauth-app-utils
pip install -e path/to/allianceauth-app-utils/utils-test-app[test]
```

Then add `"utils_test_app"` to `INSTALLED_APPS` in the settings of your installation and run:

```sh
python manage.py test utils_test_app.tests
```

Use the editable installs (`-e`) shown above, so that changes to the code or tests are picked up without reinstalling.

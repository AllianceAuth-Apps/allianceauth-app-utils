============
Installation
============

Add ``allianceauth-app-utils`` to the dependencies of your app, e.g. in ``pyproject.toml``:

.. code-block:: toml

    dependencies = ["allianceauth-app-utils>=1.34"]

Then import what you need, e.g.:

.. code-block:: python

    from app_utils.logging import LoggerAddTag

The test data factories in :mod:`app_utils.testdata_factories` also need ``factory_boy`` in your test environment.

.. note::

    App Utils is a standard Python distribution package, not a Django app. There is nothing to add to ``INSTALLED_APPS`` and there are no migrations to run.

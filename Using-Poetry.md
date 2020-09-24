# Using [Poetry](https://python-poetry.org/)

## Basics

Poetry is primarily used in this project to standardize Python package installations across each of our machines without discrepancy.

### `poetry install`

Run this command at the project root directory to install all the required Python packages as detailed in `pyproject.toml`.

If you are running this for the first time, a virtualenv will be created which can be activated with `poetry shell`.

### `poetry shell`

Always run this command to activate the virtualenv if you are doing any Python development.

If you do not run this command, the required Python packages for this project will not be available and you will get a `ModuleNotFoundError`.

### `poetry update`

This will make sure the correct versions of any required Python packages (as specified in the `pyproject.toml` file) are installed.

It is wise to do this after pulling from the repository as changes to the requirements may have been made.

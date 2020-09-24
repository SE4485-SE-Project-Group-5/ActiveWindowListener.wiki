# Using [Invoke](http://www.pyinvoke.org/)

## Basics

Invoke is used in this project as a task runner, replacing the need for multiple batch scripts or developmental Python scripts to perform actions such as cleaning, downloading libraries, building, packaging, etc. Conceptually, it is similar to Make, which is not easily available to a Windows development environment.

The tasks are laid out in `tasks.py` and are decorated with the `@task` decorator.

Make sure you have activated the virtualenv with `poetry shell` before running an `inv` command.

### `inv --list`

Run this command at to view all the available tasks.

### `inv task1 [--task1-opts] ... taskN [--taskN-opts]`

This command allows you to run a task that is implemented in `tasks.py`. For example, you can run `inv clean` to remove all the generated Python bytecode from the project.

Note that you can chain together tasks. For instance, running `inv clean build` will run the `clean` task followed by the `build` task.



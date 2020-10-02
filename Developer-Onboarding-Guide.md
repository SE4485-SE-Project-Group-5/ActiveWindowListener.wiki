# Developer Onboarding Guide

**Disclaimer**: This project was extremely disorganized and incomplete. Many *many* parts were left unfinished (to see what I mean do a global search for "TODO"). There wereduplicate assets scattered among the root directory and in `react-ui` and unfinished attempts at an installation process and/or an automation process, several different locations have (differing) lists of (mostly not deprecated) dependencies for various different platforms, and the "build" script is a hacky pseudo-shell script that is meant to be run with Git Bash.

I went through and made attempt to mitigate some of these issues by adding [Poetry](https://python-poetry.org/), a Python dependency management tool, and by cleaning up a bunch of the code to the best of my ability.

Here is a revamped step-by-step guide on getting a development environment properly set up for this project:

## Requirements

1. Windows 10
2. [Python 3.7.9](https://www.python.org/downloads/release/python-379/)
   - Add to User Path
   - Add to System Path
   - Ensure `python` command points to Python 3.7.9 (run `get-command python` in PowerShell)
3. [Poetry](https://python-poetry.org/)
4. [Nodejs 14.x.x.x](https://nodejs.org/en/download/current/)
5. [Yarn](https://classic.yarnpkg.com/en/docs/install/#windows-stable)
6. [MongoDB Server 4.4](https://www.mongodb.com/download-center/community)
   - Add to User Path
7. [Graphviz 2.38](https://graphviz.gitlab.io/_pages/Download/Download_windows.html) [[msi](https://graphviz.gitlab.io/_pages/Download/windows/graphviz-2.38.msi), [zip](https://graphviz.gitlab.io/_pages/Download/windows/graphviz-2.38.zip)]
   - Add to User Path
   - Add to System Path

For each of these, I used the `winget` CLI to install as opposed to downloading and installing manually from the website, but you can use whatever tool you'd like provided you are able to install the above versions.

If you're not too attached to PyCharm, consider using [VS Code](https://code.visualstudio.com/). It provides a built-in Git GUI, an integrated terminal, IntelliSense for every language relevant to this project, and you can also configure it to automatically activate Poetry.

## Setup


### Clone this repository with Git

   - Navigate to project parent directory and run `git clone https://github.com/SE4485-SE-Project-Group-5/ActiveWindowListener.git`

### Install Python dependencies

   - Navigate to project root with `cd ActiveWindowListener`
   - Create Poetry virtualenv with `poetry env use python`
   - Install dependencies with `poetry install`

### Activate Poetry virtualenv

   - Run `poetry shell` (always make sure this has been done before running any Python scripts)

### Install npm dependencies

   - Navigate to the UI directory with `cd react-ui`
   - Install dependencies by running `yarn`

### Navigate back to the project root

   - Run `cd ../`

## Test the Environment

### Test development environment

Run `python flair.py` or `inv start` to run the application in development mode. This should open the app and present the typical interface once the server starts.

After a couple of seconds, the various processes that are running should show up in the table and the various details of your activity should show up underneath.

Click the button to generate a visual and a PDF should be opened with a graphical view of your activity.

This entire GUI is also accessible at `http://localhost:43968/` in your web browser. From there you can use you browser's development tools for the React side of things.

### Test Build

To build the executable, run `inv build`. Ensure application built successfully by running `./dist/flair/flair.exe` and comparing the application to that of the development environment.

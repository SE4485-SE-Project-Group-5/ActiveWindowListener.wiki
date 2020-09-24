# Project Information

## General

The application essentially consists of an activity monitor written in Python connected to a [React](https://reactjs.org/) frontend.

There are (informally) 5 main components

1. Active Window Listening
1. UI Rendering
1. Bridge
1. Flow Diagram Generation
1. MongoDB Server

Each one of these are further detailed below:

## Active Window Listening

### Relevant Modules
- [pynput](https://pypi.org/project/pynput/) (keyboard/mouse listening)
- [pywin32](https://pypi.org/project/pywin32/) (window monitoring)
- [pillow](https://pypi.org/project/pillow/) (get all icons from `Program Files` and `Program Files (x86)`)

### Files/Folders
- apis/input_methods/ (keyboard/mouse listening)
- apis/monitoring_details/ (window monitoring)

## UI Rendering

### Relevant Modules
- [react](https://reactjs.org/) (JavaScript UI framework)

### Files/Folders
- react-ui/ (frontend root directory)
- static/ (web assets storage)
- templates/ (web html root)

## Bridge

### Relevant Modules
- [flask](https://reactjs.org/) (local server)
- [pywebview](https://pypi.org/project/pywebview/) (window for React UI)

### Files/Folders
- app.py (Flask application script)
- flair.py (main application script)
- flask_blueprints/ (route definitions)

## Flow Diagram Generation

### Relevant Modules
- [graphviz](https://pypi.org/project/pywebview/) (Python interface to Graphviz binaries)

### Files/Folders
- apis/diagram.py (diagram generation script)

## MongoDB Server

### Relevant Modules
- [pymongo](https://pypi.org/project/pymongo/) (Python interface to MongoDB)

### Files/Folders
- apis/mongo/ (modules for mongo client, server and analytics)
- mongo/ (mongo output)







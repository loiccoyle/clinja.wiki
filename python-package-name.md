Say you want to use be a be able to use the name of the python package in your templates e.g. for a `setup.py` template file.

Add the following to your `dynamic.py`:
```python
# This is clinja's dynamic source.
# Use this file to dynamically compute jinja variables form the variables
# provided at run time:

# TEMPLATE (Path): Path to the template, is None when using stdin.
# DESTINATION (Path): Path to the destination, is None when using stdout.
# RUN_CWD (Path): Directory were the clinja command was run.
# STATIC_VARS (dict): Dictionary of static variables.

# This file should populate the DYNAMIC_VARS dictionary:

# DYNAMIC_VARS (dict): Dictionary of dynamic variables.


def prep_folders(folders: list) -> list:
    '''Takes a list of pathlib Paths, and return a list of parent directories.
    '''
    folders = [folder for folder in folders if folder is not None]
    folders = [folder.parent if not folder.is_dir() else folder for folder in folders]
    return folders


def get_py_package(check_folders: list) -> str:
    '''Iterate through the folders and try to find a folder containing an __init__.py.
    If it does, returns the folder name.
    '''
    for folder in check_folders:
        for f in (d for d in folder.glob('*') if d.is_dir() and d.name not in ['tests', 'test']):
            if (f / '__init__.py').is_file():
                return f.name

check_folders = prep_folders([DESTINATION, RUN_CWD, TEMPLATE])
DYNAMIC_VARS['py_package'] = get_py_package(check_folders)
```

# See it in action
[![asciicast](https://asciinema.org/a/2LWF56FesjCPYoaHwNeOqsENr.svg)](https://asciinema.org/a/2LWF56FesjCPYoaHwNeOqsENr)
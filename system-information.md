To use system information in your templates, add the following to your `dynamic.py`:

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
import platform


DYNAMIC_VARS['python_version'] = platform.python_version()
DYNAMIC_VARS.update(platform.uname()._asdict())
```

# See it in action
[![asciicast](https://asciinema.org/a/cWL6s8Zc8baizjKijzjtwbulC.svg)](https://asciinema.org/a/cWL6s8Zc8baizjKijzjtwbulC)
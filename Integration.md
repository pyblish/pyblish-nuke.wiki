This page will walk you through integrating Pyblish with The Foundry Nuke.

<br>
<br>
<br>

### Prerequisities

Make sure you have installed Pyblish before continuing.

- See [Installing Pyblish](https://github.com/pyblish/pyblish/wiki/Installation)

<br>
<br>
<br>

### Introduction

The integration comes in the form of a menu-item called *"Publish"*, located directly under `File`.

![image](https://cloud.githubusercontent.com/assets/2152766/7269936/f64c8cc8-e8cf-11e4-9550-6d3c70ce6b02.png)

Once clicked, it will display a Pyblish graphical user interface

<br>
<br>
<br>

### Installation

Ensure Pyblish for Nuke is on your PYTHONPATH and run this within Nuke.

**Snippet**

```python
import pyblish_nuke
pyblish_nuke.setup()
```

You can then show the Pyblish graphical user interface by calling `show()`.

```python
pyblish_nuke.show()
```

<br>
<br>
<br>

### Persistence

It is recommended that you allow Pyblish to load upon launching Nuke. For this, you have two options.

1. Add the above **snippet** to your `%HOMEPATH%/.nuke/menu.py`
2. Add the `pyblish_nuke/nuke_path` directory to your `NUKE_PATH` environment variable

(2) You can find your `nuke_path` directory here:

```bash
pyblish-nuke/pyblish_nuke/nuke_path
```

As you will find, this directory contains a `menu.py` with the exact same command. Nuke will run this upon startup, along with any other `menu.py` available.
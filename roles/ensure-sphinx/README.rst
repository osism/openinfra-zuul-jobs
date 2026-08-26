Ensure Sphinx is installed

Installs Sphinx. Also installs any dependencies needed. These can be provided
in one of: (a) a ``doc`` dependency group in ``pyproject.toml``, (b) a
``doc/requirements.txt`` file, (c) a ``releasenotes/requirements.txt`` file, or
(d) a ``test-requirements.txt`` file. The first file found in that order will
be the one used.

All pip installs are done with a provided constraints file, if given.

**Role Variables**

.. zuul:rolevar:: constraints_file

   Optional path to a pip constraints file for installing python libraries.

.. zuul:rolevar:: doc_building_packages
   :default: []

   List of python packages to install for building docs. The default
   package list is based on the python version in use.

.. zuul:rolevar:: doc_building_extra_packages
   :default: []

   List of python additional packages to install for building docs.
   By default this list is empty.

.. zuul:rolevar:: sphinx_python
   :default: python3

   **Deprecated**
   Version of python to use, only supports ``python3``.

.. zuul:rolevar:: zuul_work_virtualenv
   :default: ~/.venv

   Virtualenv location in which to install things.

.. zuul:rolevar:: zuul_work_dir
   :default: {{ zuul.project.src_dir }}

   Directory to operate in.

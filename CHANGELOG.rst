=======
History
=======

UNRELEASED
==========

- Dropped support for Python 3.10 (EOL).
- Added full type annotations and exported types (via ``py.typed``).
- Suppress the Windows hard-error dialog that ``LoadLibraryW`` would raise when a plugin
  DLL has unresolved imports (e.g. a conflicting dependency version bundled inside the
  plugin). The OS error is now captured and raised as the new ``SharedLibraryLoadError``
  exception instead of blocking the process with a modal dialog.
- Plugin discovery is now resilient to individual load failures: ``get_plugins_available``
  skips broken plugins with a warning, and the new ``get_plugins_available_and_failures``
  method returns the successful plugins together with a list of ``PluginLoadFailure``
  records so callers can surface the reason to the user.
- ``SharedLibraryLoadError`` and ``PluginLoadFailure`` now carry a ``diagnostics`` field,
  a structured ``LoadDiagnostics | None`` describing the DLL search environment at load
  time: the effective ``PATH`` entries, the directories registered via
  ``os.add_dll_directory``, and any library bundled with the plugin that is shadowed by
  a same-named file earlier on ``PATH`` (the failure mode behind a plugin resolving the
  wrong copy of a dependency, e.g. a conflicting Anaconda installation). It is ``None``
  when no load was attempted (e.g. the shared library was never found); otherwise call
  ``LoadDiagnostics.collect()`` to build one, inspect its fields directly, or use
  ``str(diagnostics)`` for the same rendered block as before. The generated C++
  ``HookCaller::load_impls_from_library`` raises the same information on Windows (as
  UTF-8, whatever the system language), and reports ``dlerror()`` plus
  ``LD_LIBRARY_PATH`` on Linux.
- ``HookManGenerator`` now always writes and reads the generated plugin files as UTF-8, so
  non-ASCII captions and author names no longer depend on the system encoding.

0.8.0 (2025-08-18)
==================
- Allow install multiple versions of the same plugin.

0.7.0 (2025-06-10)
==================

- Add a new ``requirements`` property which allows specifying any additional requirements for plugins.
- Add support for packaging Linux libraries with version suffixes (e.g. `libhookman.so.1.0.0`).

0.6.0 (2025-02-28)
==================

- Dropped support for old Python versions, requiring Python 3.10+.
- Add CHANGELOG.rst to plugin generator

0.5.0 (2023-02-10)
==================

- Allow to add some extra text to created hmplugin file.


0.4.0 (2020-10-23)
==================

- When removing plugins they are first moved to a ``.trash`` dir and not directly deleted.
- Allow HookManager to call hooks of a specific plugin.


0.3.0 (2019-12-16)
==================

- Rename the parameter ``dst_path`` to ``dest_path`` on ``install_plugin`` method.
- ``install_plugin`` now returns the name of the plugin when the installation is successful.
- Now the library path dir is added to ``PATH`` environment variable before load the library (Only on Windows).
- Added an optional "extras" entry to plugin definition yaml:

  - "extras" is a dictionary for adding (key, value) customized options, accessible in ``PluginInfo.extras``;
  - Plugin generation accepts a dict of default (key, value) pairs to be added to ``extras``;


0.2.0 (2019-02-08)
==================

- Moved load hook function code to ``HookCaller.load_impls_from_library`` function implemented in C++. This
  enables using hook functionality in projects which don't use Python as their entry point.

- ``HookSpecs`` now accepts an ``extra_includes`` argument, which can be used to add custom ``#include`` directives
  to the generated ``HookCaller.hpp`` file.

- ``HookCaller`` now contains a ``std::vector`` of functions bound to plugin implementations. This allows multiple
  plugins to implement the same hook; how the results of each call is to behave is responsibility of the caller.

  Because of this, the following classes/methods have been removed because they are no longer relevant:

  * ``ConflictBetweenPluginsError``
  * ``ConflictStatus``
  * ``HookMan.ensure_is_valid``
  * ``HookMan.get_status``


- Generated files now sport a "do not modify" comment header.

- Generation of the bindings code for ``HookCaller`` is skipped if ``specs.pyd_name`` is not defined.

- Code generation is now available directly in the command-line through the commands:

  * ``python -m hookman generate-plugin-template``
  * ``python -m hookman generate-project-files``
  * ``python -m hookman generate-hook-specs-h``
  * ``python -m hookman package-plugin``

- Explicitly declare ``extern "C"`` calling convention in the ``hook_specs.h`` file.

- The ``INIT_HOOKS`` macro has been removed as it didn't have any useful function.

0.1.7 (2018-08-23)
==================

- First Release on PyPI.

0.1.6 (2018-08-23)
==================

- Never released, deployment error.

0.1.5 (2018-08-23)
==================

- Never released, deployment error.


0.1.4 (2018-08-23)
==================

- Never released, deployment error.

0.1.3 (2018-08-23)
==================

- Never released, deployment error.


0.1.2 (2018-08-23)
==================

- Never released, deployment error.


0.1.1 (2018-08-23)
==================

- Never released, deployment error.
- Dropping bumperversion and using setuptool_scm

0.1.0 (2018-08-23)
==================

- Never released, deployment error.

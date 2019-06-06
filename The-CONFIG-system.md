The configuration system provides a simple run-time database for accessing and modifying attributes of a running application. These can include:
* low-level operating system attributes (such as the PID of the running process),
* low-level resources or limits (such as physical memory or maximum execution time)
* component attributes (such as the default database cache level, or the currently open pools or indexes),
* language runtime configuration (such as the LOADPATH for C or Scheme modules), 
* text I/O settings, such as the character encoding or maximum display lengths or depths;
* logging/tracing behavior, such as general or component loglevels
* defining application information, such as ports or addresses
* application customization information, such as messages or preferences.

The data model for the configuration system is a flat key-value database where the keys are strings (ignoring case and punctuation) and the values are arbitrary LISP objects. Some keys are *storage-based*: where specifying or getting values simply stores or retrieves a value. Other keys are *method-based*: so that getting or specifying a value takes actions which may include modifying run-time state or making external changes (writing to files, network, etc).

## Scheme functions

The Scheme interface to the config system uses either symbols or strings (interchangably and equivalently) as configuration settings. There are five core functions:
* `(CONFIG *key* [*default*])` gets the configuration value identified by *key*;
* `(CONFIG! *key* *value*)` updates the configuration setting identified by *key* with *value*;
* `(CONFIG-DEFAULT! *key* *value*)` updates a configuration setting if it has not been modified by a previous call to `CONFIG!` or `CONFIG-DEFAULT!`.
* `(LOAD-CONFIG *source*)` loads a *configuration file* from *source* which is usually a filename.
* `(CONFIG-DEF! *key* *handlerfn*)` declares a handler for the configuration setting *key*. If *key* has already been configured, *handlerfn* is called immediately; otherwise, it is invoked by `CONFIG!` or `CONFIG-DEFAULT!`.

For example,
```
(CONFIG 'PID)
7997
```

```
(CONFIG 'CWD)
"/home/haase/test"
```

```
(CONFIG! 'CWD "/home/haase")
(CONFIG 'CWD)
"/home/haase"
```

```
(CONFIG! 'CACHELEVEL 2)
```

The utility module `VARCONFIG` contains macros and functions to simplify the definition of user-space configuration settings, especially exposing module-scoped variables as configuration settings.

## Where CONFIG settings come from

Programs can use `CONFIG!` explicitly to set configuration information. In addition, all FramerD executables take configuration settings on their command line as arguments of the form `*key*=*value*` which are processed on startup and otherwise ignored as script arguments.

Configuration settings can also come from shell environment variables of the form `FD_*key*`, for example, `FD_CACHELEVEL` or `FD_DOTLOAD` (which controls the automatic loading of home directory configuration files).

Configuration settings can be assembled together into files which can be used as application profiles. Currently, a configuration file has one of two forms. Textual configuration files consist of lines of the form
```
*key*=*value*
```
and uses semicolon or hash marks as comment characters. Expressive configuration files consist of Lisp expressions of the form:
```
(*key* *value*)
```
which are read without being evaluated, but can make limited use of *read macros* for live customization.

The configuration setting `CONFIG` adds a config file to the current environment, so that:
```
(CONFIG! 'CONFIG "file.cfg")
```
loads the config file `file.cfg` if it hasn't already been (or isn't currently being) loaded. This can be used to implement inheritance of configuration files. In this scenario, it's helpful to know that configuration files are processed from top to bottom.

Configuration settings can also be specified by files in the file system. The contents of the file `/etc/framerd/config/*key*` (the exact path may differ) are taken as a default value for the configuration setting *key*. When a setting is referenced (by calling `CONFIG`) or implemented (by `CONFIG-DEF!`) this default value may be read unless a non-default value has already been expressed.

## The .fdconfig file

When `fdconsole` starts, it reads the config file `.fdconfig` from the user's home directory. This can be overriden by the configuration setting `DOTLOAD` which can be specified either on the command line or in the environment variable `FD_DOTLOAD`.

## Servlet configs

When FramerD servlets are started by the web server (currently only Apache), the Apache file can specify configuration settings using the `FDServletConfig` command implemented by the `mod_fdserv` module. These are then passed to the invocation of `fdservlet` as command line configuration settings.





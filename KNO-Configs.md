KNO's **config system** provides a unified way to configure and
customize applications and services at runtime. This also provides a
way to interrogate or customize KNO irself.

The *config system* is organized around named *settings* which
describe aspects of KNO's current environment. The value of a setting
is accessed by the `CONFIG` function:
````console
#|kno>| (config 'KNOVERSION)
#|=>| "5.0.1"
````

Other settings describe details of the current machine, operating system, or process, for example:
````console
#|kno>| (config 'DIRECTORY)
#|=>| "/src/kno/docs/wiki"
#|kno>| (config 'ELAPSED)
#|=>| "/src/kno/docs/wiki"
#|kno>| (config 'STARTED)
#|=>| "/src/kno/docs/wiki"
#|kno>| (config 'PID)
#|=>| 11977
#|kno>| (config 'PPID)
#|=>| 3713
#|kno>| (config 'HOSTNAME)
#|=>| 3713
````

Many settings (like `PID`) are read-only, but others can be modified by using `CONFIG!`:
````console
#|kno>| (config! 'DIRECTORY "/src/kno/docs")
#|kno>| (config 'DIRECTORY)
#|=>| "/src/kno/docs
````
This is one way to change your current working directory in KNO (there
are others). The config system can be used to configure applications
(including KNO itself) at startup or while operating. Config settings
can be specified programatically (as above), provided on the command
line, bundled into *config profiles*, stored in file system
directories, or inherited from the Unix environment.

## Setting configs

Every Kno executable (and scripts which use Kno) can take
configuration settings on the command line with the form
`*setting*=*value*`. So if you start `knoc` (the Kno command line
application) thus:

````shell
% knoc DIRECTORY=/tmp
````
`knoc` will start up in the `/tmp` directory. 
````

Configuration settings can also come from applications which start up
Kno processes. For instance, when Apache launches a Kno servlet, the
Apache configuration can specify configuration settings (or profiles)
to pass to Kno.

In some cases, KNO can get config settings from the environment. If
the config setting `ENVCONFIG` is true, KNO checks the environment
variable `KNO_*setting*` for an initial value for *setting*. Of
course, `ENVCONFIG` needs to be set in some other way before this can
be used!

## Config profiles

Configuration settings can be assembled together into files called
*profiles*. These files can take two forms currently. A plaintext
configuration file has a series of lines of the form:
```
*setting*=*value*
```
which can use semicolon or hash marks as comment characters.

An *expressive* configuration file consist of Lisp expressions of the
form:
```
(*key* *value*)
```
which are read without being evaluated, but can make limited use of
*read macros* for live customization.

A config profile can be loaded with `LOAD-CONFIG`, so:
````console
#|kno>|# (load-config "~/example.cfg")
````
loads the config file `example.cfg` from the user's home directory.





The utility module `VARCONFIG` contains macros and functions to
simplify the definition of user-space configuration settings,
especially exposing module-scoped variables as configuration settings.

## Where CONFIG settings come from

Programs can use `CONFIG!` explicitly to set configuration
information. In addition, all KNO executables take configuration
settings on their command line as arguments of the form
`*key*=*value*` which are processed on startup and otherwise ignored
as script arguments.

Configuration settings can also come from shell environment variables
of the form `FD_*key*`, for example, `FD_CACHELEVEL` or `FD_DOTLOAD`
(which controls the automatic loading of home directory configuration
files).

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





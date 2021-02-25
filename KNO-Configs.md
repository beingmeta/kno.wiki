<!-- <title>Kno Configs</title> -->

KNO's **config system** provides a unified and extensible way to
configure and customize applications and services at runtime. It also
provides a way to interrogate or customize KNO itself.

The *config system* is organized around named *settings* which
describe aspects of KNO's current environment. The names of settings
are case-insensitive, normalize hierarchical punctuation (`/', ':', and '\') to ':',
and normalize replace whitespace and other punctuation sequences to `_`. So `domain.ROOT.DIR`,
`domain:root_dir`, and `domain/ROOT-dir` are all the same setting. From Scheme, either symbols
or strings can be used to specify config settings. Internally, KNO uses normalized uppercase symbols.

The value of a setting is accessed by the `CONFIG` function:
````console
#|kno>| (config 'KNOVERSION)
#|=>| "5.0.1"
````

Other settings describe details of the current machine, operating
system, or process, for example:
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

Many settings (like `PID`) are read-only, but others can be modified
by using `CONFIG!`. For example, the current directory is a config setting,
so we can change the current working directory thus:
````console
#|kno>| (config! 'DIRECTORY "/src/kno/docs")
#|kno>| (config 'DIRECTORY)
#|=>| "/src/kno/docs
#|kno>| (getcwd)
#|=>| "/src/kno/docs
````

The config system can be used to configure applications
(including KNO itself) at startup or while operating. Config settings
can be specified programatically (as above), provided on the command
line, bundled in local or remote *config files*, stored in file system,
or inherited from the Unix environment.

## Multiple values for a setting

Config settings may also be distinguished by how they handle multiple
values. When a setting is configured more than once, some settings
(like the module load path) accumulate values while others (like the
current directory) replace the current value. Some settings can only
be initialized so that attempts to reset the value signal errors.

By default, config settings are *cumulative* so that all configured
values are recorded and applied. When there are multiple values,
`CONFIG` returns a list of the values in the order they were set. (And
if a list is stored as a config value, `CONFIG` will return a list of
that single value.

Specific settings may have associated *handlers* which determines how the
configured values are interpreted and combined or whether, for example,
only the first or most recent setting applies. Some settings are implemented
in a way which is *write once*, so that once they are set (or once their setting is
applied), they cannot be changed. For example, the `USER` config
setting, which can only be modified if the current user is privileged (e.g.. 'root'),
is usually write once, since it changes the applications effective userid to
another unprivileged user.

## Default configs

Config settings can be given *default values* which only take effect
if the setting has not already been configured. These values are
provided by `CONFIG-DEFAULT!` which is just like `CONFIG!` but defines
a default value. So we have:
````console
#|knoc>| (config-default! 'first-setting 8)
#|knoc>| (config! 'first-setting 9)
#|knoc>| (config 'first-setting)
#|=>|# (8 9)
#|knoc>| (config! second-setting 11)
#|knoc>| (config-default! second-setting 13)
#|knoc>| (config second-setting)
#|=>|# 11

````

## Specifying CONFIG settings

Programs can use `CONFIG!` and `DEFAULT-CONFIG!` explicitly to set
configuration information.

## Command line CONFIG settings

Every Kno executable (and scripts which use Kno) takes configuration
settings on the command line with the form `*setting*=*value*`. So if
you start `knoc` (the Kno command line application) thus:

````shell
% knoc DIRECTORY=/tmp
````
`knoc` will start up in the `/tmp` directory. 
````

Configuration settings can also come from applications which start up
Kno processes. For instance, when Apache launches a Kno servlet, the
Apache configuration can specify configuration settings which are passed to
the servlet.

## Config settings from the environment

In some cases, KNO can get config settings from the environment. If
the config setting `ENVCONFIG` is true, KNO checks the environment
variable `KNO_*setting*` for an initial value for *setting*. Of
course, `ENVCONFIG` needs to be set in some other way before this can
be used!

## Config profiles

Configuration settings can be assembled together into files called
*profiles* with two formats. A plaintext
configuration profile has a series of lines of the form:
```
*setting*=*value*
```
and use semicolon or hash marks as comment characters.

An LSD (lisp structured data) configuration profile consist of Lisp expressions of the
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
loads the config profile `example.cfg` from the user's home directory.

A corresponding function `LOAD-DEFAULT-CONFIG` does the same, but all
of the settings in the file are processed as default configs.

The default KNO environment allows the use of URLs in specifying config files.

## Read macros for configs

To help in writing config profiles, several special read macros can be
used within config profiles. For security reasons, the version of these
macros used in config files don't provide general access to KNO's
compute environment. They can't specify a form to evaluate or a function
to apply.

`#:env:<var>` or `#:env"var"` evaluates to an environment variable in
the current process environment. The string form (`#:env"var"`) is
case-sensitive, so references `#:env"USER"` and `#:env"user"` usually
yield different results. The colon form (`#:env:<var>`) always looks
for uppercase environment variables, so `#:env:user` will just look
for the environment variable `USER`.

`#:path"*filepath*"` looks up *filepath* relative to the application's
current directory, though *filepath* can also be an absolute path.

`#:source"*filepath*"` looks up *filepath* relative to directory where
the config file is based.

`#:config:*setting*"` looks up the config setting *setting*.

`#:now` gets a timestamp object for the current moment. Variant forms
`#:now:*aspect*` returns *aspect* of the current moment,
e.g. `#:now:year` returns the current year.

## The `CONFIG` config setting

The configuration setting `CONFIG` adds a config profile to the current
environment, so that:
```
(CONFIG! 'CONFIG "file.cfg")
```
loads the config profile `file.cfg` if it hasn't already been (or isn't
currently being) loaded. This can be used to implement inheritance of
configuration files. In this scenario, it's helpful to know that
configuration files are processed from top to bottom.

The `CONFIG` config setting signals an error if the requested profile
(file, URL, or other reference) doesn't exist. The variant `OPTCONFIG` simply
ignores the setting if the referenced profile can't be read.

## Config directories

Configuration settings can also be specified by files in the file
system. The *config path* specifies a set of directories where files
provide default values or particular config settings. The filenames
have the form `*dir*/*setting*` where setting is normalized for case
and punctuation. In standard installs, the default config path
includes `/etc/kno/config/` and `/usr/share/kno/config/`. For `knoc`,
if `DOTLOAD` is true, the directory `~/.knoconfigs/` in the user's home
directory is added. Other applications or frameworks may add
additional config paths.

## The .knoconfig file

When `knoc` starts, it reads the config file `.kno.cfg` from the
user's home directory. This can be overriden by the configuration
setting `DOTLOAD` which can be specified either on the command line or
in the environment variable `KNO_DOTLOAD`.

## Servlet configs

When FramerD servlets are started by the web server (currently only
Apache), the Apache file can specify configuration settings using the
`KnoConfig` command implemented by the `mod_kno`
module. These are then passed to the invocation of `knoweb` as
command line configuration settings.

## Defining new settings

The KNO primitive `CONFIG-DEF!` defines the handler for a config setting. This procedure takes a name and an optional value. If the value is not provided, the procedure gets the value of the setting; if the values is provided it sets or adds the value to the setting.

For example, we could implement a `CWD` config setting (another version of `DIRECTORY` above) as:
```
(config-def! 'CWD
  (lambda (setting (val))
     (cond ((unbound? val) (getcwd))
           ((and (string? val) (file-directory? val)) (setcwd val))
           (else (irritant val |NotADirectory|)))))
```

## VARCONFIG

The `varconfig` module simplifies the implementation of new config settings. In it's simplest form,
`(varconfig! *setting* *variable*)` defines the config setting *setting* to read or set the value
of the variable *variable* in the lexical context `varconfig!` expression. (` varconfig!` is a SCHEME macro).

The full form of `varconfig!` is:
```
(varconfig! *setting* *variable* [*parser*] [*combiner*] [*docstring*])
```
Where *parser* is called to handle string configs (for instance, from the command line or a plaintext config file),
and *combiner* is a function of two arguments that is used to combine a new setting with the current value of *variable*.
If *parser* is #t, the KNO arg parser (a variant on the LISP reader) is used to interpret string values.

The `varconfig` module provides a variety of utility functions to use as both parsers and combiners, e.g. parsers such as `config:number`, `config:boolean`, `config:symbol`, `config:integer`, etc and combiners such as `config:choice`, `config:push`, `config:pushnew`, or `config:replace`.



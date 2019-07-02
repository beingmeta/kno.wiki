<!-- <title>Kno Configs</title> -->

KNO's **config system** provides a unified and extensible way to
configure and customize applications and services at runtime. It also
provides a way to interrogate or customize KNO itself.

The *config system* is organized around named *settings* which
describe aspects of KNO's current environment. The names of settings
are case-insensitive and treat all punctuation characters as
identical, so `ROOT.DIR`, `root_dir`, and `ROOT:dir` are all the same
setting. From Scheme, symbols are used for config variables.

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
by using `CONFIG!`:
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

## Multiple values for a setting

Config settings may also be distinguished by how they handle multiple
values. When a setting is configured twice, which one applies. By
default, config settings are *cumulative* so that all configured
values are recorded and applied. When there are multiple values,
`CONFIG` returns a list of the values in the order they were set. (And
if a list is stored as a config value, `CONFIG` will return a list of
that single value.

The code that uses or responds to a config setting determines how the
values are combined or whether, for example, only the first or most
recent setting applies. Some settings are implemented in a way which
is *write once*, so that once they are set (or once their setting is
applied), they cannot be changed. For example, the `USER` config
setting, which can only be modified by a privileged user, is usually
write once, since it changes the applications effective userid to
another non privilged user.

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
Apache configuration can specify configuration settings (or profiles)
to pass to Kno.

## Config settings from the environment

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

A corresponding function `LOAD-DEFAULT-CONFIG` does the same, but all
of the settings in the file are processed as default configs.

## Read macros for configs

To help in writing config files, several special read macros can be
used within config files. For security reasons, the version of these
macros used in config files don't provide general access to KNO's
compute environment. They can't specify a form to eval or a function
to apply.

`#:env:<var>` or `#:env"var"` evaluates to an environment variable in
the current process environment. The string form (`#:env"var"`) is
case-sensitive, so references `#:env"USER"` and `#:env"user"` may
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

The configuration setting `CONFIG` adds a config file to the current
environment, so that:
```
(CONFIG! 'CONFIG "file.cfg")
```
loads the config file `file.cfg` if it hasn't already been (or isn't
currently being) loaded. This can be used to implement inheritance of
configuration files. In this scenario, it's helpful to know that
configuration files are processed from top to bottom.

The `CONFIG` config setting signals an error if the requested file
doesn't exist. The variant `OPTCONFIG` simply ignores the setting if
the file doesn't exist.

## Config directories

Configuration settings can also be specified by files in the file
system. The *config path* specifies a set of directories where files
provide default values or particular config settings. The filenames
have the form `*dir*/*setting*` where setting is normalized for case
and punctuation. In standard installs, the default config path
includes `/etc/kno/config/` and `/usr/share/kno/config/`. For `knoc`,
if `DOTLOAD` is true, the directory `~/.knoconfig/` in the user's home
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


```title:Assorted configuration settings```

## Version info

<dl>
  <dt><strong>FDVERSION</strong></dt>
  <dd>Get the FramerD version string</dd>
  <dt><strong>FDREVISION</strong></dt>
  <dd>Get the FramerD revision identifier</dd>
  <dt><strong>FDBRANCH</strong></dt><dd>Get the FramerD branch name</dd>
  <dt><strong>FDMAJOR</strong></dt><dd>Get the FramerD major version number</dd>
  <dt><strong>U8VERSION</strong></dt><dd>Get the libu8 version string</dd>
  <dt><strong>U8REVISION</strong></dt><dd>Get the libu8 revision identifier</dd>
  <dt><strong>U8MAJOR</strong></dt><dd>Get the libu8 major version number</dd>
 </dl>

## Logging 

<dl>
  <dt><strong>LOGLEVEL</strong></dt>
  <dd>Required priority for messages to be displayed</dd>
  <dt><strong>LOGLEVEL</strong></dt>
  <dd>Required priority for messages to be displayed</dd>
  <dt><strong>LOGLEVEL:STDOUT</strong></dt><dd>Required priority for messages to be displayed on stdout</dd>
  <dt><strong>LOGLEVEL:STDERR</strong></dt><dd>Required priority for messages to be displayed on stderr</dd>
  <dt><strong>LOGINDENT</strong></dt><dd>String for indenting multi-line log messages</dd>
  <dt><strong>LOGPREFIX</strong></dt><dd>Prefix for log messages (default '[')</dd>
  <dt><strong>LOGSUFFIX</strong></dt><dd>Suffix for log messages (default ']\n')</dd>
  <dt><strong>LOGDATE</strong></dt><dd>Whether to show the date in log messages</dd>
  <dt><strong>LOGPROCINFO</strong></dt><dd>Whether to show PID/appid info in messages</dd>
  <dt><strong>LOGTHREADINFO</strong></dt><dd>Whether to show thread id info in messages</dd>
  <dt><strong>LOGELAPSED</strong></dt><dd>Whether to show elapsed time in messages</dd>
  <dt><strong>LOG:DATE</strong></dt><dd>Whether to show the date in log messages</dd>
  <dt><strong>LOG:ELAPSED</strong></dt><dd>Whether to show elapsed time in messages</dd>
  <dt><strong>LOG:THREADID</strong></dt><dd>Whether to show thread id info in messages</dd>
  <dt><strong>THREADDEBUG</strong></dt><dd>Whether to output thread debug messages</dd>
  <dt><strong>THREADLOGLEVEL</strong></dt><dd>Loglevel to use for thread debug messages</dd>
  <dt><strong>LOGFN</strong></dt><dd>the default log function</dd>
  <dt><strong>LOGFNS</strong></dt><dd>additional log functions</dd>
  <dt><strong>REQ:LOGLEVEL</strong></dt><dd>whether to use FramerD per-request logging</dd>
  <dt><strong>REQ:LOGONLY</strong></dt><dd>only use per-request logging (when available) for loglevels &gt;= this</dd>
</dl>

# Implementation limits

<dl>
  <dt><strong>FIXMAX</strong></dt><dd>The maximum fixnum value</dd>
  <dt><strong>MAXFIX</strong></dt><dd>The maximum fixnum value</dd>
  <dt><strong>FIXMIN</strong></dt><dd>The minimum fixnum value</dd>
  <dt><strong>MINFIX</strong></dt><dd>The minimum fixnum value</dd>
  <dt><strong>UINTMAX</strong></dt><dd>Maximum value for an underlying unsigned INT</dd>
  <dt><strong>INTMAX</strong></dt><dd>Maximum value for an underlying unsigned INT</dd>
  <dt><strong>INTMIN</strong></dt><dd>Maximum value for an underlying unsigned INT</dd>
</dl>

## Process information/limits

<dl>
  <dt><strong>PID</strong></dt><dd>system process ID (read-only)</dd>
  <dt><strong>PPID</strong></dt><dd>parent's process ID (read-only)</dd>

  <dt><strong>RUNUSER</strong></dt><dd>Set the user ID for this process</dd>
  <dt><strong>RUNGROUP</strong></dt><dd>Set the group ID for this process</dd>
  <dt><strong>RUNBASE</strong></dt><dd>Path prefix for program state files</dd>
  <dt><strong>STDOUT</strong></dt><dd>Redirect standard output to file</dd>
  <dt><strong>STDERR</strong></dt><dd>Redirect standard output to file</dd>
  <dt><strong>STDIN</strong></dt><dd>Redirect standard input to file</dd>
  <dt><strong>PIDFILE</strong></dt><dd>Write PID to file, delete on exit</dd>
  <dt><strong>APPID</strong></dt><dd>application ID used in messages and SESSIONID</dd>
  <dt><strong>ARGV</strong></dt><dd>the vector of args (before parsing) to the application (no configs)</dd>
  <dt><strong>RAWARGS</strong></dt><dd>the vector of args (before parsing) to the application (no configs)</dd>
  <dt><strong>CMDARGS</strong></dt><dd>the vector of parsed args to the application (no configs)</dd>
  <dt><strong>ARGS</strong></dt><dd>the vector of parsed args to the application (no configs)</dd>
  <dt><strong>STRINGARGS</strong></dt><dd>the vector of args (before parsing) to the application (no configs)</dd>
  <dt><strong>CONFIGARGS</strong></dt><dd>config arguments passed to the application (unparsed)</dd>
  <dt><strong>EXENAME</strong></dt><dd>the vector of args (before parsing) to the application (no configs)</dd>

  <dt><strong>MAXCPU</strong></dt><dd>Max CPU execution time limit</dd>
  <dt><strong>MAXRSS</strong></dt><dd>Max resident set (RSS) size</dd>
  <dt><strong>MAXCORE</strong></dt><dd>Max core dump size</dd>
  <dt><strong>MAXNPROC</strong></dt><dd>Max number of subprocesses</dd>
  <dt><strong>MAXFILES</strong></dt><dd>Max number of open file descriptors</dd>
  <dt><strong>MAXSTACK</strong></dt><dd>Max stack depth</dd>
  <dt><strong>CORELIMIT</strong></dt><dd>Set core size limit</dd>
  <dt><strong>CPULIMIT</strong></dt><dd>Set cpu time limit (in seconds)</dd>
  <dt><strong>RSSLIMIT</strong></dt><dd>Set resident memory limit</dd>
  <dt><strong>VMEMLIMIT</strong></dt><dd>Set total VMEM limit</dd>
  <dt><strong>HEAPLIMIT</strong></dt><dd>Set total heap (DATA segment) limit</dd>
  <dt><strong>STACKLIMIT</strong></dt><dd>Size of the stack (in bytes or as a factor of the current size)</dd>
</dl>

## AWS configuration information

<dl>
  <dt><strong>AWS:ACCOUNT</strong></dt><dd>()</dd>
  <dt><strong>AWS:REGION</strong></dt><dd>()</dd>
  <dt><strong>AWS:KEY</strong></dt><dd>()</dd>
  <dt><strong>AWS:SECRET</strong></dt><dd>()</dd>
  <dt><strong>AWS:TEMPLATES</strong></dt><dd>()</dd>
  <dt><strong>AWS:CONFIG</strong></dt><dd>()</dd>
  <dt><strong>CURLCACHE:DEFAULT</strong></dt><dd>()</dd>
  <dt><strong>AWS:V4ERR</strong></dt><dd>()</dd>
  <dt><strong>AWS:CURLCACHE</strong></dt><dd>()</dd>
</dl>

## Configuration settings for the `OTIMIZE` module

<dl>

  <dt><strong>OPTLEVEL</strong></dt><dd>()</dd>
  <dt><strong>OPTIMIZE:LEVEL</strong></dt><dd>()</dd>
  <dt><strong>OPTIMIZE:FCNREFS</strong></dt><dd>()</dd>
  <dt><strong>OPTIMIZE:OPCODES</strong></dt><dd>()</dd>
  <dt><strong>OPTIMIZE:BINDOPS</strong></dt><dd>()</dd>
  <dt><strong>OPTIMIZE:SUBSTS</strong></dt><dd>()</dd>
  <dt><strong>OPTIMIZE:LEXREFS</strong></dt><dd>()</dd>
  <dt><strong>OPTIMIZE:REWRITE</strong></dt><dd>()</dd>
  <dt><strong>OPTIMIZE:ALIASFNS</strong></dt><dd>()</dd>
  <dt><strong>OPTIMIZE:STATICFNS</strong></dt><dd>()</dd>
  <dt><strong>OPTIMIZE:STATICPRIMS</strong></dt><dd>()</dd>
  <dt><strong>OPTIMIZE:PERSIST</strong></dt><dd>()</dd>
  <dt><strong>OPTIMIZE:KEEPSOURCE</strong></dt><dd>()</dd>
  <dt><strong>OPTWARN</strong></dt><dd>()</dd>
  <dt><strong>OPTIMIZE:CHECKUSAGE</strong></dt><dd>()</dd>
</dl>

# Thread related settings

<dl>
  <dt><strong>ALLTHREADS</strong></dt><dd>All active LISP threads</dd>
  <dt><strong>THREAD:BACKTRACE</strong></dt><dd>Whether errors in threads print out full backtraces</dd>
  <dt><strong>THREAD:LOGLEVEL</strong></dt><dd>The log level to use for thread-related events</dd>
  <dt><strong>THREAD:LOGEXIT</strong></dt><dd>Whether to log the normal exit values of threads</dd>
  </dl>

# Module loading settings

<dl>
  <dt><strong>LOADPATH</strong></dt><dd>Directories/URIs to search for modules (not sandbox)</dd>
  <dt><strong>SAFELOADPATH</strong></dt><dd>Directories/URIs to search for sandbox modules</dd>
  <dt><strong>UPDATEMODULES</strong></dt><dd>Modules to update automatically on UPDATEMODULES</dd>
  <dt><strong>LIBSCM</strong></dt><dd>The location for bundled modules (prioritized before loadpath)</dd>
  <dt><strong>DLOAD:PATH</strong></dt><dd>Add directories for dynamic compiled modules</dd>
  <dt><strong>DLOAD:TRACE</strong></dt><dd>Whether to announce the loading of dynamic modules</dd>

 </dl>

<dl>
  <dt><strong>CACHELEVEL</strong></dt>
  <dd>Sets a level of time/memory tradeoff [0-3], default 1</dd>

  <dt><strong>MODULE</strong></dt>
  <dd>Specify modules to be used by the default live environment</dd>
 <dt><strong>CONFIGDATA</strong></dt>
  <dd>Directory for looking up config entries</dd>
  <dt><strong>CWD</strong></dt><dd>Get/set the current working directory</dd>
  <dt><strong>TRACECONFIG</strong></dt><dd>whether to trace configuration</dd>
 <dt><strong>QUIET</strong></dt><dd>Whether to minimize console output</dd>

  <dt><strong>UTF8WARN</strong></dt><dd>warn on bad UTF-8 sequences</dd>
  <dt><strong>UTF8ERR</strong></dt><dd>fail (error) on bad UTF-8 sequences</dd>
  <dt><strong>RANDOMSEED</strong></dt><dd>random seed used for stochastic operations</dd>
  <dt><strong>CHECKUTF8</strong></dt><dd>check that strings are valid UTF-8 on creation</dd>
  <dt><strong>LOGCMD</strong></dt><dd>Whether to display command line args on entry and exit</dd>
  <dt><strong>SESSIONID</strong></dt><dd>unique session identifier</dd>
  <dt><strong>FASTEXIT</strong></dt><dd>whether to recycle session state on exit</dd>
  <dt><strong>EXIT:FAST</strong></dt><dd>whether to recycle session state on exit</dd>
  <dt><strong>LOGDIR</strong></dt><dd>Root FramerD logging directories</dd>
  <dt><strong>SHAREDIR</strong></dt><dd>Shared config/data directory for FramerD</dd>
  <dt><strong>DATADIR</strong></dt><dd>Data directory for FramerD</dd>
  <dt><strong>SOURCES</strong></dt><dd>Registered source files</dd>
  <dt><strong>U8:MMAPTHRESH</strong></dt><dd>Size at which u8_big_alloc starts using MMAP</dd>
  <dt><strong>HASH:BIGTHRESH</strong></dt><dd>Number of buckets at which hashtables use bigalloc</dd>
  <dt><strong>BUFIO:BIGTHRESH</strong></dt><dd>Size of binary buffers to use bigalloc</dd>
  <dt><strong>ATEXIT</strong></dt><dd>Procedures to call on exit</dd>
  <dt><strong>EXITING</strong></dt><dd>Whether this process is exiting</dd>
  <dt><strong>UMASK</strong></dt><dd>The UMASK of the current process</dd>
  <dt><strong>GROUP</strong></dt><dd>The default group for the ucrrent process</dd>
  <dt><strong>MAXCHARS</strong></dt><dd>Max number of chars to show in strings</dd>
  <dt><strong>MAXELTS</strong></dt><dd>Max number of elements to show in vectors/lists/choices, etc</dd>
  <dt><strong>NUMVEC:SHOWMAX</strong></dt><dd>Max number of elements to show in numeric vectors</dd>
  <dt><strong>PACKETFMT</strong></dt><dd>How to dump packets to ASCII (16 = hex,64 = base64,dflt = ascii-ish)</dd>
  <dt><strong>OIDS:NUMERIC</strong></dt><dd>Whether to use custom formatting for OIDs</dd>
  <dt><strong>PPRINT:MAXCHARS</strong></dt><dd>Maximum number of characters when pprinting strings</dd>
  <dt><strong>PPRINT:MAXBYTE</strong></dt><dd>Maximum number of bytes when pprinting packets</dd>
  <dt><strong>PPRINT:MAXELTS</strong></dt><dd>Maximum number of elements when pprinting sequences or choices</dd>
  <dt><strong>PPRINT:MAXDEPTH</strong></dt><dd>Maximum depth for recursive printing</dd>
  <dt><strong>PPRINT:LISTMAX</strong></dt><dd>Maximum number of elements when pprinting lists</dd>
  <dt><strong>PPRINT:VECTORMAX</strong></dt><dd>Maximum number of elements when pprinting vectors</dd>
  <dt><strong>PPRINT:CHOICEMAX</strong></dt><dd>Maximum number of elements when pprinting choices</dd>
  <dt><strong>PPRINT:KEYSMAX</strong></dt><dd>Maximum number of keys when pprinting tables</dd>
  <dt><strong>PPRINT:INDENTS</strong></dt><dd>PPRINT indentation rules</dd>
  <dt><strong>LOCALMODULES</strong></dt><dd>value of LOCAL_MODULES</dd>
  <dt><strong>LOCALSAFEMODULES</strong></dt><dd>value of LOCAL_SAFE_MODULES</dd>
  <dt><strong>INSTALLEDMODULES</strong></dt><dd>value of INSTALLED_MODULES</dd>
  <dt><strong>INSTALLEDSAFEMODULES</strong></dt><dd>value of INSTALLED_SAFE_MODULES</dd>
  <dt><strong>SHAREDMODULES</strong></dt><dd>value of SHARED_MODULES</dd>
  <dt><strong>SHAREDSAFEMODULES</strong></dt><dd>value of SHARED_SAFE_MODULES</dd>
  <dt><strong>BUILTINMODULES</strong></dt><dd>value of BUILTIN_MODULES</dd>
  <dt><strong>BUILTINSAFEMODULES</strong></dt><dd>value of BUILTIN_SAFE_MODULES</dd>
  <dt><strong>UNPACKAGEDIR</strong></dt><dd>value of UNPACKAGE_DIR</dd>
  <dt><strong>USEDTBLOCK</strong></dt><dd>Use the DTBLOCK dtype code when appropriate</dd>
  <dt><strong>CHECKDTSIZE</strong></dt><dd>whether to check returned and real dtype sizes</dd>
  <dt><strong>TIDYSTACKS</strong></dt><dd>Whether to include raw ops in stacks when source is available</dd>
  <dt><strong>PROFILING</strong></dt><dd>Whether to profile function applications by default</dd>
  <dt><strong>PROFILED</strong></dt><dd>Functions declared for profiling</dd>
  <dt><strong>FCNID:LEAK</strong></dt><dd>Leak values stored behind function IDs, to avoid use after free due to dangling references</dd>
  <dt><strong>BUILDINFO</strong></dt><dd>Information about compile-time features</dd>
  <dt><strong>STREAMS:LOGLEVEL</strong></dt><dd>LOGLEVEL for binary streams</dd>
  <dt><strong>BACKGROUND</strong></dt><dd>indexes in the default search background</dd>
  <dt><strong>DEFAULTPOOL</strong></dt><dd>Default location for new OID allocation</dd>
  <dt><strong>TEMPINDEX:SIZE</strong></dt><dd>default size for tempindex caches</dd>
  <dt><strong>ACIDFILES</strong></dt><dd>Maintain acidity of individual file pools and indexes</dd>
  <dt><strong>DRIVERBUFSIZE</strong></dt><dd>The size of file streams used in database files</dd>
  <dt><strong>ASYNC</strong></dt><dd>Assume asynchronous DType servers</dd>
  <dt><strong>OIDDISPLAY</strong></dt><dd>Default oid display level [0-3]</dd>
  <dt><strong>DBLOGLEVEL</strong></dt><dd>Default log level for database messages</dd>
  <dt><strong>PREFETCH</strong></dt><dd>Whether to prefetch for large operations</dd>
  <dt><strong>POOLS</strong></dt><dd>pools used for OID resolution</dd>
  <dt><strong>INDEXES</strong></dt><dd>indexes opened</dd>
  <dt><strong>DBCONNRESERVE</strong></dt><dd>Number of connections to keep for each DB server</dd>
  <dt><strong>DBCONNCAP</strong></dt><dd>Max number of connections (default) for each DB server</dd>
  <dt><strong>DBCONNINIT</strong></dt><dd>Number of connections to initially create for each DB server</dd>
  <dt><strong>LOOKUPOID</strong></dt><dd>Functions and slotids for lookup up objects by name (@?name)</dd>
  <dt><strong>ONSAVE</strong></dt><dd>Functions to run when saving databases</dd>
  <dt><strong>BIGPOOL:LOGLEVEL</strong></dt><dd>The default loglevel for bigpools</dd>
  <dt><strong>FILEINDEX:SIZE</strong></dt><dd>The default size for file indexes</dd>
  <dt><strong>HASHINDEX:SIZE</strong></dt><dd>The default size for hash indexes</dd>
  <dt><strong>HASHINDEX:LOGLEVEL</strong></dt><dd>The default loglevel for hashindexs</dd>
  <dt><strong>TAILCALL</strong></dt><dd>Enable/disable tail recursion in the Scheme evaluator. This may cause various source packages to break in some or all cases.</dd>
  <dt><strong>BUGDIR</strong></dt><dd>Save exceptions to this directory</dd>
  <dt><strong>GPROFILE</strong></dt><dd>Set filename for the Google CPU profiler</dd>
  <dt><strong>LOGTESTS</strong></dt><dd>Whether to log failed tests, rather than treating them as errors</dd>
  <dt><strong>FAILEDTESTS</strong></dt><dd>All failed tests</dd>
  <dt><strong>DLOADPATH</strong></dt><dd>Add directories for dynamic compiled modules</dd>
  <dt><strong>LOCKEXPORTS</strong></dt><dd>Lock the exports of modules when loaded</dd>
  <dt><strong>LOCKMODULES</strong></dt><dd>Lock bindings of source modules after they are loaded</dd>
  <dt><strong>STATICMODULES</strong></dt><dd>Convert function values in a module into static values</dd>
  <dt><strong>LOADMODULE</strong></dt><dd>Specify modules to be loaded</dd>
  <dt><strong>LOADMODULE:SANDBOX</strong></dt><dd>Whether LOADMODULE loads from the sandbox</dd>
<dt><strong>CONFIG</strong></dt><dd>Add a CONFIG file/URI to process</dd>
  <dt><strong>DEFAULTS</strong></dt><dd>Add a CONFIG file/URI to process as defaults</dd>
  <dt><strong>OPTCONFIG</strong></dt><dd>Add an optional CONFIG file/URI to process</dd>
  <dt><strong>TRACELOAD</strong></dt><dd>Trace file load starts and ends</dd>
  <dt><strong>TRACELOADCONFIG</strong></dt><dd>Trace config file loading</dd>
  <dt><strong>TRACELOADEVAL</strong></dt><dd>Trace expressions while loading files</dd>
  <dt><strong>APPMODS</strong></dt><dd>Which modules to load into the application environment</dd>
  <dt><strong>APPLOAD</strong></dt><dd>Which files to load into the application environment</dd>
  <dt><strong>APPEVAL</strong></dt><dd>Which functions/forms to execute to set up the application environment</dd>
  <dt><strong>SQLEXEC</strong></dt><dd>whether direct execution of SQL strings is allowed</dd>
  <dt><strong>TEMPROOT</strong></dt><dd>Template for generating temporary directory names</dd>
  <dt><strong>TEMPDIRS</strong></dt><dd>Declared temporary directories to be deleted on exit</dd>
  <dt><strong>KEEPDIRS</strong></dt><dd>Temporary directories to not be deleted on exit</dd>
  <dt><strong>KEEPTEMP</strong></dt><dd>Temporary directories to not be deleted on exit</dd>
  <dt><strong>STACKDUMP</strong></dt><dd>File to store stackdump information on errors</dd>
 <dt><strong>LIVELOAD</strong></dt><dd>Files to be reloaded as they change</dd>
  <dt><strong>SERVEPOOLS</strong></dt><dd>OID pools to be served</dd>
  <dt><strong>PRIMARYPOOL</strong></dt><dd>OID pool where new OIDs are allocated</dd>
  <dt><strong>SERVEINDEXES</strong></dt><dd>indexes to be served</dd>
  <dt><strong>DBSERV:LOGLEVEL</strong></dt><dd>the dbserv loglevel</dd>
  <dt><strong>LOCKSFILE</strong></dt><dd>location of the persistent locks file</dd>
  <dt><strong>BROWSEINFO</strong></dt><dd>How to display OIDs for browsing in HTML/XML</dd>
  <dt><strong>BROWSEOIDURI</strong></dt><dd>Default anchor URI for OID references</dd>
  <dt><strong>BROWSEOIDCLASS</strong></dt><dd>Default HTML CSS class for OID references</dd>
  <dt><strong>ERRORSTYLESHEET</strong></dt><dd>Default style sheet for web errors</dd>
  <dt><strong>MAILHOST</strong></dt><dd>SMTP host</dd>
  <dt><strong>MAILDOMAIN</strong></dt><dd>SMTP default domain</dd>
  <dt><strong>MAILFROM</strong></dt><dd>SMTP default from</dd>
  <dt><strong>CACHEMARKUP</strong></dt><dd>Whether to cache markup generated from unparsing XML</dd>
  <dt><strong>CGIPREP</strong></dt><dd>Functions to execute between parsing and responding to a CGI request</dd>
  <dt><strong>XSENDFILE</strong></dt><dd>Header for using the web server's X-SENDFILE functionality</dd>
  <dt><strong>XREDIRECT</strong></dt><dd>Header for using the web server's X-REDIRECT functionality</dd>
  <dt><strong>LOGCGI</strong></dt><dd>Whether to log CGI bindings passed to FramerD</dd>
  <dt><strong>QUERYONPOST</strong></dt><dd>Whether to parse REST query args when there is POST data</dd>
  <dt><strong>CGI:PROTECT</strong></dt><dd>Fields to avoid binding directly for CGI requests</dd>
  <dt><strong>CURL:LOGLEVEL</strong></dt><dd>Loglevel for debugging CURL calls</dd>
  <dt><strong>CURL:USERAGENT</strong></dt><dd>What CURL should use as the default user agent string</dd>
  <dt><strong>CURL:REDIRECTS</strong></dt><dd>Maximum number of redirects to allow</dd>
  <dt><strong>SHOWTIME</strong></dt><dd>Threshold for displaying execution time</dd>
  <dt><strong>PROMPT</strong></dt><dd>Eval prompt (within #||#s)</dd>
  <dt><strong>DBGMAXCHARS</strong></dt><dd>Max number of string characters to display in debug message</dd>
  <dt><strong>DBGMAXELTS</strong></dt><dd>Max number of sequence/choice elements to display in debug message</dd>
  <dt><strong>STARTUPTIME</strong></dt><dd>Report startup times when longer than N seconds</dd>
  <dt><strong>CONSOLEWIDTH</strong></dt><dd>Number of characters available for pretty-printing console output</dd>
  <dt><strong>SHOWELTS</strong></dt><dd>Number of elements to initially show in displaying results</dd>
  <dt><strong>BUGDUMPS</strong></dt><dd>Where to create directories for saving backtraces</dd>
  <dt><strong>BUGURLBASE</strong></dt><dd>The base URL for referencing HTML backtraces</dd>
  <dt><strong>BUGBROWSE</strong></dt><dd>The command to use to open saved backtraces</dd>
  <dt><strong>HTMLDUMPS</strong></dt><dd>Whether to dump HTML versions of backtraces</dd>
  <dt><strong>LISPDUMPS</strong></dt><dd>Whether to dump LISP object versions of backtraces</dd>
  <dt><strong>DTYPEDUMPS</strong></dt><dd>Whether to dump binary DTYPE versions of backtraces</dd>
  <dt><strong>TEXTDUMPS</strong></dt><dd>Whether to plaintext versions of backtraces</dd>
  <dt><strong>SAVEBACKTRACE</strong></dt><dd>Whether to always save backtraces in the history</dd>
  <dt><strong>SHOWBACKTRACE</strong></dt><dd>Whether to always output backtraces to stderr</dd>
  <dt><strong>DOTLOAD</strong></dt><dd>Whether load .fdconsole or other dot files</dd>
  <dt><strong>BUGLOG</strong></dt><dd>Where to dump console errors</dd>
  <dt><strong>LOADMOD</strong></dt><dd>Which modules to load into the application environment</dd>
  <dt><strong>LOADFILE</strong></dt><dd>Which files to load into the application environment</dd>
  <dt><strong>INITS</strong></dt><dd>Which functions/forms to execute to set up the application environment</dd>
  <dt><strong>STOPFILE</strong></dt><dd>File to wait to exist before starting</dd>
  <dt><strong>LOGDELUGE</strong></dt><dd>()</dd>
  <dt><strong>LOGDETAIL</strong></dt><dd>()</dd>
  <dt><strong>LOGDEBUG</strong></dt><dd>()</dd>
  <dt><strong>LOGINFO</strong></dt><dd>()</dd>
  <dt><strong>LOGNOTICE</strong></dt><dd>()</dd>
  <dt><strong>LOGWARN</strong></dt><dd>()</dd>
  <dt><strong>LOGERR</strong></dt><dd>()</dd>
  <dt><strong>LOGCRIT</strong></dt><dd>()</dd>
  <dt><strong>LOGALERT</strong></dt><dd>()</dd>
  <dt><strong>LOGPANIC</strong></dt><dd>()</dd>
  <dt><strong>CONFIG:TRUE</strong></dt><dd>()</dd>
  <dt><strong>CONFIG:FALSE</strong></dt><dd>()</dd>
  <dt><strong>LOGCTL</strong></dt><dd>()</dd>
  <dt><strong>CURLCACHE</strong></dt><dd>()</dd>
  <dt><strong>MIME:CHARSET</strong></dt><dd>()</dd>
  <dt><strong>MIME:DEFAULT</strong></dt><dd>()</dd>
  <dt><strong>MELTPOINT</strong></dt><dd>()</dd>
  <dt><strong>MT:THREADCOUNT</strong></dt><dd>()</dd>
  <dt><strong>MTT:THREADCOUNT</strong></dt><dd>()</dd>
  <dt><strong>MTVERBOSE</strong></dt><dd>()</dd>
  <dt><strong>S3ROOT</strong></dt><dd>()</dd>
  <dt><strong>S3SCHEME</strong></dt><dd>()</dd>
  <dt><strong>AWS:S3ERRS</strong></dt><dd>()</dd>
  <dt><strong>S3PATHSTYLE</strong></dt><dd>()</dd>
  <dt><strong>S3:RETRIES</strong></dt><dd>()</dd>
  <dt><strong>S3:RETRYWAIT</strong></dt><dd>()</dd>
  <dt><strong>S3WEBSITES</strong></dt><dd>()</dd>
  <dt><strong>S3CACHE</strong></dt><dd>()</dd>
  <dt><strong>S3:HEADCACHE</strong></dt><dd>()</dd>
  <dt><strong>AWS:S3URLMAP</strong></dt><dd>()</dd>
  <dt><strong>AWS:S3DISKMAP</strong></dt><dd>()</dd>
  <dt><strong>GP:URLSUBST</strong></dt><dd>()</dd>
  <dt><strong>GPATH:HANDLERS</strong></dt><dd>()</dd>
  <dt><strong>GPATH:DIRMODE</strong></dt><dd>()</dd>
  <dt><strong>GPATH:GUESSENCODING</strong></dt><dd>()</dd>
  <dt><strong>PARSETIME/USAFMT</strong></dt><dd>()</dd>
  <dt><strong>EDITLINE</strong></dt><dd>Whether to use EDITLINE for the console</dd>
  </dl>

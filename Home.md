Py-CI simplifies the deployment of continuous integration workflows for repos on github. The key components in configuring Py-CI are the global and repo-level XML settings files.

# `global.xml` File

The global configuration file has settings that affect _all_ the repositories installed on the server.

```xml
<?xml version="1.0"?>
<variables>
  <var name="GATEWAY" value="gateway.url.com" />
  <var name="FROM" value="no-reply@ci.url.com" />
  <var name="CUSTBIN" value="/usr/local/bin/mytester" />
  <var name="CUSTPATH" value="/Users/dev/data/" />
  <var name="WIKI" value="wiki.url.com/wiki/core" />
  <var name="DATAFILE" value="~/.ci.data.json" />
  <var name="ARCHFILE" value="~/.ci.archive.json" />
  <var name="VENV" value="ci" />
</variables>
```

Each `<var>` entry in the global configuration file specifies a name-value pair. Custom variables can also be defined and referenced later in the `repo.xml` file. Variables with special meaning are:

- **_GATEWAY_**: defines the FQDN of the email server to use when sending email notifications.
- **_FROM_**: defines the email address that notifications are sent from. It does not have to exist.
- **_WIKI_**: defines the FQDN and (optionally) a relative path to the wiki core files (i.e. the folder that contains the `api.php` page.
- **_DATAFILE_**: specifies the path to a JSON file that tracks which github repos are being monitored by the CI server when it is run with the `-cron` parameter.
- **_ARCHFILE_**: specifies the path to the JSON archive file. The archive tracks specific pull requests for those repos being monitored by the server.
- **_VENV_**: the name of a `virtualenv` (managed by `virtualenvwrapper`) that will be initialized before the CI server attempts to run the checks and tests. *Required* in order to run CI server.
- **_SERIAL_**: when true, the CI server will never run two repository checks at the same time. This is _only_ useful if the unit tests are extremely disk intensive, since most servers have multiple cores. The default is to run in parallel. See details on [crontab implementation](https://github.com/rosenbrockc/ci/wiki/Cron-Implementation).

Other custom variables with unique names can be referenced (they needn't be capitalized) in the `repo.xml` file by using `@CUSTVAR` (i.e. `@` followed by the variable name, case-sensitive). Once you have created a global configuration file, you should reference it using an environment variable:

```
export PYCI_XML="~/path/to/global.xml"
```

You will want to add that line to your bash profile so that the variable is also available when the cron runs.

# `repo.xml` File

Each repo that the CI server monitors needs its own XML settings file. When a new repo is "installed" by the CI server, the location of its settings file is saved. Each time the repo is monitored by cron, the current state of the settings file is used; any changes made in the meanwhile take effect.

```xml
<?xml version="1.0"?>
<cirepo name="diaconis" user="rosenbrockc" apikey="[key]"
	staging="~/ci/diaconis">
  <cron frequency="5" emails="rosenbrockc@gmail.com"
	notify="start, timeout, error, success" />
  <testing timeout="120">
    <command>runtests.py fortran/ -stagedir unittests/ -rerun "*"</command>
    <command>@CUSTBIN tests/scripts.py</command>
    <command>cd @CUSTPATH; path tests/builders.py</command>
  </testing>
  <wiki user="wikibot" password="botpassward"
	basepage="Harmonic Analysis" />
  <static>
    <file path="/some/local/path/file.ext" target="./static/file.ext" />
    <folder path="/some/local/folder/" target="./lib/static" />
  </static>
</cirepo>
```

As can be seen from the example above, the repository level settings are a little bit more complicated than the global settings file. Each of the tags and attributes is explained in [Repository Level Settings](https://github.com/rosenbrockc/ci/wiki/Repository-Level-Settings).

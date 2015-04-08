The repository settings XML file describes everything that the CI server needs to monitor, test and document the predictable outcomes of merging a pull request into the master branch of a repo. The specific tags and attributes are described below:

```xml
<?xml version="1.0"?>
<cirepo name="rosenbrockc/diaconis" user="rosenbrockc" apikey="[key]"
	staging="~/ci/diaconis" organization="byu-msg">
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

## `<cirepo>` Tag

The root node in the XML document, this tag describes the repository that the CI server needs to monitor and test when new pull requests are submitted.

- **_name_**: the _full_ name of the repository on github. It usually takes the form user/repository, but for organizationally controlled repositories, it can also be orgname/repository.
- **_user_**: the github user name of a user with push access on the repository. This can be a bot user for security purposes. If the repo is owned by an organization, then the user should have push access to that repo under the organizations access settings.
- **_apikey_**: the API key generated for _user_ that has write access permissions. The write permissions are required to update status messages on the commits.
- **_organization_**: is the name of the organization that owns the repository. If _organization_ is specified, then _only_ the organization's repositories are checked for the existence of the repo specified in _name_.
- **_staging_**: the path on the local, CI server where the staging repo will be created and maintained. When a new pull request is submitted, a testing branch is created with the head of the pull request. After switching to that testing branch, the local state of the repository is as if the pull request was merged.

`<cirepo>` also has a set of child tags. Each one has its own section below. The following are _required_ tags in order for the CI server to function correctly:

- `<testing>`
- `<wiki>`

All other tags are optional. However, take note of the default values for the optional tags; when they aren't specified, the settings are still present with their default values.

## `<testing>`

This tag specifies the tests to perform and optionally sets a limit on the total execution time for the tests.

- **_timeout_**: the maximum number of _minutes_ that the tests are allowed to run for. Default: infinity.

A `<testing>` tag can have multiple `<command>` tags, each specifying a command to execute as the inner XML of the tag. The commands will be run from within the folder specified by the _staging_ attribute on `<cirepo>`. As long as the executable is resolvable from that location, the tests will run. Each test is run using the account of the user that _installed the cron_ on the server using `ci.py -setup`.

In addition to hard-coded paths and executables, the `<command>` tags have access to any of the global variables specified in [`global.xml`](https://github.com/rosenbrockc/ci/wiki). For example, if a `<var>` is declared with `name="CUSTEXEC"`, then the `<command>` tag can reference that value using `@CUSTEXEC`. The replacement is a simple string replacement for `@VARNAME`. No word boundaries are considered.

The commands are run in parallel using the python `multiprocessing` module. For information on how to create unit tests that play nicely with the CI server, see [generating unit testing executables](https://github.com/rosenbrockc/ci/wiki/Generating-Unit-Testing-Executables).

## `<wiki>` Tag

Specifies the login credentials and base page for saving the results of the unit tests to the wiki. We recommend creating a wiki bot account to do this. When the pages are created or edited, they are marked as bot edits. Since the password will be saved in plaintext in this settings file, the bot account should have only limited read/write access, but no administrative powers.

- **_user_**: the name of the bot user account to login with.
- **_password_**: the bot's password.
- **_basepage_**: the wiki page describing the repository. Links to specific unit test results are added each time a pull request is processed and tested. A new page is also created for each link with details about the testing and the current status of the testing.

**IMPORTANT:** in order for the CI server to function, the wiki base page must have:

```html
<!--@CI:Placeholder-->
```

in the location on the wiki page where the CI unit test result's links should be place. Each time a new pull request is processed, a link is added to the page by replacing `<!--@CI:Placeholder-->` with `* [[link]]\n<!--@CI:Placeholder-->`.

## `<cron>` Tag

This tag specifies the frequency with which the repository will be checked by the CI server as well as notification settings for the automated testing.

- **_frequency_**: the time interval (in minutes) between checks of the repository for new pull requests. Default: 5.
- **_emails_**: a comma-separated list of emails that should be notified when pull request events trigger in the CI server. The events that get notified are specified in _notify_. NOTE: the notifications are not throttled in any way; each email address will receive a notification email for _every_ event subscribed to and for _every_ repo independently. Since pull requests don't actually happen that often, it doesn't seem unreasonable. Default: None.
- **_notify_**: a comma separated subset of the options `start` (when a new pull request has been `git` initialized and the unit testing is about to start); `timeout` (when the tests run too long and have to be force-cancelled); `error` (if the _CI server_ has an uncaught exception in its processing); `success` (if the pull request unit tests all completed _and_ passed with 100%); `failure` (if the pull request unit tests ran correctly but reported less than 100%). Default: None.

If no events are specified in _notify_, no emails will be sent, even if there are email addresses configured in the _emails_ attribute. Some default email templates ship as package data with Py-CI (in `repo/pyci/templates`). They are named by the event keys (described in _notify_) and have extensions `.txt` or `.html`. When the emails are sent, the templates are used directly from that folder.

## `<static>` Tag

Especially in the case of unit tests, lots of the data required for the testing never changes. `<static>` allows you to configure _local_ files and folders on the CI server as part of the repo. When the repo is created and then merged with the pull request, the static data is _first_ copied to the repo directory like this:

```
rsync -t -u -r /static/folder /repo/folder
cd /repo
git init
git remote add origin [repo git url]
git add /repo/folder
git pull origin master
```

Using those commands the static files are first put in place before pulling the additional, missing files from the remote repository. This can save lots of bandwidth for large data files used in unit testing. The `<static>` tag has two possible child tags, `<file>` and `<folder>`. The attributes on the tags are identical; the only difference is that they are handled differently in the syncing (folders are copied recursively with all their contents).

- **_path_**: the path to the file/folder on the local server.
- **_target_**: should start with a `./`, where `.` signifies the repo's staging directory. The staging directory is set using the _staging_ attribute on `<cirepo>`.
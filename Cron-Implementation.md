Here we summarize the way the cron tab gets configured, why it is configured that way and how to work with it.

## Request Frequency Control

The [repository settings](https://github.com/rosenbrockc/ci/wiki/Repository-Level-Settings) allow the user to specify how often to check the remote repository for new pull requests. Since that value can be any number of minutes, we choose to configure the cron tab to run _every_ minute. When the cron runs, it checks whether the elapsed time since each repo ran is less than the frequency interval. If it isn't the repo gets run again and the time gets updated once it is finished.

Because the unit tests can take time to run, we don't want multiple instances of the script in memory to have queued the same repos for checking and testing. To overcome this, we only ever process a single repo at a time. When the script determines the next repo to run, it first loads the latest state of the data file to see which repos are being run at the moment. Before any time-intensive tests are run, the database is updated and written to disk to show that the repo is being processed by another script instance. If nothing needs to be done, the scripts only interaction with the disk is to read the database and repository XML files.

## Cron Tab Settings

As mentioned above, the cron runs every minute by default. This can be adjusted at installation time (i.e. when calling `ci.py -setup` by adding `-cronfreq [integer minutes]`. For example `ci.py -setup -cronfreq 5` sets the cron to only run every 5 minutes. The interval doesn't matter since any repos that need to be run get visited, irrespective of when they were supposed to run. Setting any other value than 1 obviously means that the check times are no longer exact. The frequency for checks may not always be exactly equal to the interval specified.
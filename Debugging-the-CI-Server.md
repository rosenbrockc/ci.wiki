When you have setup PyCI on your local server, the following commands may be helpful while testing the installation or troubleshooting problems.

- `ci.py -disable`: if something is going wrong with the cron, you may want to stop it from querying the server every minute. You can re-enable it with `ci.py -enable`.
- `crontab -l`: lists all the installed crontabs and the commands that they run.
- `ci.py -rollback`: will remove the crontab as well as any other files PyCI installed, setting things back to how they were.
- `> /var/email/[your username]` will clear out your email if you keep getting notifications of errors.
- `ci.py -l`: lists all the installed repositories on the local server.

Once you have `ci.py -setup` your server, you should install a `repo.xml` file with `ci.py -install repo.xml`. Then manually run what the cron is going to do to check for errors: `ci.py -cron`. After running that, you should be able to `ci.py -l` and see the run times updated for your repos. If there are errors, you will be able to troubleshoot them.
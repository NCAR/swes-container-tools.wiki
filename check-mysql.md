```text
NAME
        check-mysql - Script to check if mysql server is running

SYNOPSIS
        check-mysql [-v|--verbose] [-w|--wait=secs]
        check-mysql -h|--help

DESCRIPTION
        check-mysql checks if the "mysql" wrapper script can actually connect with
        and query the mysql database. It returns 0 if and only if the
        server responds to a "show tables" command with a non-empty list.

        The following options are supported:

        -v|--verbose
            Do not suppress error messages. Without this option, no output
            or error messages will be displayed.

        -w|--wait=secs
            Wait up to the given number of seconds for the server to respond.

```

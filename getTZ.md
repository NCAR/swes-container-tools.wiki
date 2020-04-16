```text
NAME
        getTZ - Convert $TIMEZONE into a format suitable for the TZ variable

SYNOPSIS
        getTZ [timezone]
        getTZ --dump

DESCRIPTION
        Given a timezone name as they appear under /usr/share/zoneinfo, (e.g.
        "America/Denver"), convert the timezone to the short format suitable
        for the TZ variable (e.g., MST7MDT). If no value is given on the
        command line, the TIMEZONE environment variable is used.

        If run with the argument "--dump", all known timezone information
        will be written to standard output.

        If the host does not have a /usr/share/zoneinfo directory (e.g. the "alpine"
        distribution does not), the file "lib/zoneinfo" will be used instead;
        this file can be generated on a host with a /usr/share/zoneinfo directory using
        the --dump option.


```

```text
NAME
        mysql - Wrapper script for mysql client

SYNOPSIS
        mysql mysql_opts...
        mysql --help
        mysql -I|?

DESCRIPTION
        mysql is a simple wrapper script that initializes a temporary
        mysql configuration file with values from the environment or
        a "parmdb" parameter store and then invokes the actual mysql client.

        The --help command-line option will print help text for the wrapper
        script. The -I or -? options will print help text for the actual
        mysql client.

ENVIRONMENT
        Unless otherwise noted, the following environment variables are
        required; however, if any are missing but the PARM_DB variable is set,
        the script will use the "parmdb" script to try loading these
        variables from the $PARM_DB parameter store.

        DBLOGIN
            The mysql user to log in as.
            

        DBHOST
            The hostname ofthe mysql server.

        DBPORT
            The port to use (default="3306")

        DBPASSWORD
            The database user password.

        DBNAME
            The default database name - required if MYSQL_DATABASE is not set

        MYSQL_DATABASE
            The database name.

        PARM_DB
            The path of the directory to use as a parmdb parameter store.

SEE ALSO
        parmdb

```

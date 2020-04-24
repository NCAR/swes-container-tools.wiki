```text
NAME
        parmdb - A simple secret/parameter database

SYNOPSIS

        parmdb -p|--put=param=value [-c|--constant] [-s|--secret]
        parmdb -g|--get=param [-d|--env-default]
        parmdb -i|--init=rcfile [-c|--constant] [-s|--secret]
        parmdb -a|--load-assignments=filename
        parmdb -e|--load-env [parms]
        parmdb -f|--load-file=filename
        parmdb -l|--list[=names|secrets|values|allvalues]
        parmdb -r|--run command args...

DESCRIPTION
        This script manages a simple file-system-based object store for
        configurable parameters and secrets. It is meant to assist in
        configuring applications in Docker containers that need run-time
        parameters supplied via environment variables or via files (e.g.
        /run/secrets/*). Specifically, parameter values can be injected into
        a container in various ways, and applications can access parameters
        in various ways, without coupling the injection method and the access
        method.

        Every parameter name consist of an alphabetic character followed by
        zero or more alphanumeric or underscore characters. Every parameter
        corresponds to a file under the directory identified by the PARM_DB
        environment variable. Applications can retrieve a parameter's value by
        simply reading the appropriate file, by running "parmdb --get", or,
        if the application is invoked using "parmdb --run", by reading an
        environment variable.

        The following options are supported:

        -g|--get=param
            Retrieve the named parameter from the database and write its value
            to standard output. Note that this just does a "cat" of the
            parameter's file in the "database directory". 

        -d|--env-default
            When used with -g|--get, if the parameter does not exist in the
            database but there is a matching environment variable, the
            environment variable's value is returned.

        -p|--put=param=value
            Store a single parameter in the database.

        -i|--init=rcfile
            Source the given shell rc file and add all shell variables
            defined in the file to the database. Although any valid shell
            commands can be included in the file, the file is intended to
            contain only variable definitions, no more than one per line. The
            parmdb script identifies parameters to add to the database by
            searching the file for lines starting with "<parmname>=" and
            extracting the name at the start of the line. This is meant to
            be used when building images, rather than at application run-time,
            because source-ing an externally provided rc file at run-time
            can be a security risk.

        -c|--constant
            When used with -p|--put or -i|--init, the parameters are marked
            as constant; their value will subsequently not be changeable.

        -s|--secret
            When used with -p|--put or -i|--init, the parameters are marked
            as secret; their values will not be shown by default (see
            -l|--list).

        -a|--load-assignments=filename
            Read parameter assignments from the named file and add them to the
            database if and only if the parameters are already defined in the
            database. Blanks lines and lines starting with '#' are ignored.
            Lines ending with a backslash are concatenated with the following
            line after removing the backslash (but retaining the newline).
            No other special processing is done: no parameter or command
            substitution is supported. All non-blank, non-comment lines are
            expected to be of the form "parmname=value". This is meant 
            to be used at application run-time to read configuration/secrets
            files.

        -e|--load-env
            Copy environment variables to the database; only variables that
            have names matching already-defined parameters are added. This is
            meant to be used at application run-time to read configuration
            values/secrets from the environment.

        -f|--load-file=filename
            Use the basename of the given file as a parameter name and the
            contents of the file as the parameter value. This is
            meant to be used at application run-time to read configuration
            values/secrets from a directory.

        -l|--list[=names|secrets|values|allvalues|puts]
            List all parameters in the database, one per line. If an argument
            is given, it indicates the type of output desired: "names" will
            list only parameter names; "secrets" will list only the names
            of secrets; "values" will list names and values, but the values
            of secrets will be hidden; "allvalues" will list names and values
            of all parameters, including secrets; "puts" will list "parmdb
            --put" commands that can re-create the entire database. When
            values are shown, lines are of the form
                <parmname>='<value>'
            Any embedded single quote characters in the value are replaced
            with the sequence
                '\''
            which allows the output to be evaluated to set shell variables.
            Hidden secrets are displayed without quotes as
                <parmname>=-
            Blank secrets are displayed without quotes as
                <parmname>=
            Note that if the "-l" form is used, an argument is required.
            All arguments can be abbreviated to any leading substring (e.g.,
            "n", "na", "nam", and "name" are all valid alternatives to
            "names". Default is "values".

        -r|--run command args...
            Copy all parameters to environment variables and then exec the
            indicated command.            

        -h|--help
            Print help and quit.        

ENVIRONMENT
        PARM_DB
            The path of the directory to use as the object store. Each
            parameter is a file in the directory.

EXAMPLES
        When building the container, a simple rc file with variable definitions
        can be used to declare a set of parameters and initialize them with
        default values (e.g. "var=value"). Empty values ("var=") can be
        provided for secrets or parameters without default values:

          $ parmdb --init=param_definitions.rc
          $ parmdb --init=secret_declarations.rc --secret

        All variables in param_definitions.rc and secret_declarations.rc will
        now have a file in the parameters store. The --init option causes the
        file to be "sourced", so definitions can use parameter references,
        command interpolation, etc.

        When running the container, an entrypoint script can load parameters
        from both files and/or the environment. The --load-assignments option
        can read shell-like rc files, but will not do any special parameter or
        command interpolation:
          
          #!/bin/sh
             .
             .
             .
          parmdb --load-assignments=/run/secrets/runtime.rc
          parmdb --load-env

        An entrypoint script can copy all parameters to an application's
        environment if that's what the application expects; if this is done
        using "exec", the environment variables will be isolated to the
        application:

          #!/bin/sh
             .
             .
             .
          $ exec parmdb --run myapp

SEE ALSO
        define-parms, inject-parms, load-runtime-parms

```

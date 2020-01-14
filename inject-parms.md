```text
NAME
        inject-parms - Inject parameter values into template files

SYNOPSIS
        inject-parms [--force] input output
        inject-parms -h|--help

DESCRIPTION
        Given one or more input files containing parameter reference strings of
        the form "" or "", and/or command interpolation
        strings of the form "`command\'", use "parmdb" parameters to
        replace the strings with parameter values or command output,
        respectively and write an output file for each input file.

        Substitutions are processed exactly as if the input file contents
        were in a shell here-document and all parmdb parameters were
        environment variables.

        By default, inject-parms will not overwrite an existing file; if the --force
        option is given, it will.

        inject-parms takes two arguments. The first argument in an input file or
        directory, and the second is an output file or directory. The second
        argument cannot be a file if an input directory is specified.

        If the first argument is a file, and an output directory is specified,
        the output file will have the basename of the input file.

        If an input directory is specified, every file (recursively) under
        that directory is used as an input file and the input directory is
        structure is copied to the output directory tree.

PORTABILITY
        This script uses the "here-document" internally to handle parameter
        and command substitution. In at least some versions of the ash shell
        under alpine, if a substituted command produces no input and is alone
        on a line, the entire line will be removed; furthermore, if that line
        is preceeded by blank lines, those lines will be removed as well.

ENVIRONMENT
        PARM_DB
            The path of the directory to use as the object store. Each
            parameter is a file in the directory.

```

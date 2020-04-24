```text
NAME
        define-parms - Process .rc files containing parameter definitions

SYNOPSIS
        define-parms rcfile...
        define-parms -h|--help

DESCRIPTION
        Given one or more .rc files containing valid Bourne-shell-compatible
        commands, evaluate (source) the files, which can contain the following
        "special" commands:

            param parm=value
            secret parm=value
            const parm=value
        
        These commands are shell functions that run "parmdb --put",
        "parmdb --secret --put", and "parmdb --constant --put",
        respectively, to define a parmdb parameter, and that then set a shell
        variable with the given parameter name to the value of the parameter.

        Note that since the .rc files are sourced using /bin/sh, the files
        can contain any valid shell commands, so the values can be defined
        using parameter expansion, command expansion, etc.

EXAMPLES
        Given an .rc file containing the following lines:
          
          myfile=filea
          const dir=/tmp
          param myfile=$dir/$myfile
          secret mysecret=

        the parmdb "database" would contain a constant parameter called
        "dir" with the value "/tmp", a normal parameter called "myfile"
        with the value "/tmp/filea", and a secret called "mysecret" with a
        null value.


```

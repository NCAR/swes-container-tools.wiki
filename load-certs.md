```text
NAME
        load-certs - Load TLS certificates for a Docker container

SYNOPSIS
        load-certs indir tlsdir
        load-certs -h|--help

DESCRIPTION
        Install TLS key and certificate files to an appropriate location if and
        only if the TLS_CERT_NAME parameter is set (see the "parmdb" script).

        The script takes two arguments: an input directory name and an output
        directory name. The input directory will be searched for any .key,
        .crt, .CA.crt, or .bundle.pem files having a basename that matches
        $TLS_CERT_NAME. If a .bundle.pem file is found and there is no
        corresponding .crt and .CA.crt file, the cert files will be extracted
        from the .bundle.pem.

        The output directory will be created if necessary, as well as "certs/"
        and "private/" subdirectories.

        If no .key file can be found but the TLS_PRIVATE_KEY parameter is set,
        a .key file will be created with the value of $TLS_PRIVATE_KEY as its
        contents.

ENVIRONMENT
        PARM_DB
          The directory containing the parmdb "object database". This is
          required.

```

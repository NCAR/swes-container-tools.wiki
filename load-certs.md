```text
NAME
        load-certs - Load TLS certificates for a Docker container

SYNOPSIS
        load-certs indir tlsdir
        load-certs -h|--help

DESCRIPTION
        Install TLS key and certificate files to an appropriate location.
        The following arguments are supported:

        indir
            The input directory, which will be searched for any instances of
            a <name>.key file and either a matching <name>.bundle.pem file or 
            matching <name>.crt and <name>.CA.crt files. When a bundle.pem
            file is found, site cert (.crt) and chain (CA.crt) will be
            extracted. All found key/cert file sets will be installed.

        tlsdir
            The installation directory; key files will be copied to
            <tlsdir>/private/, and cert files will be copied to
            <tlsdir>/certs/.

```

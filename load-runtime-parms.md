```text
NAME
        load-runtime-parms - Load parameters from the environment, from files, and/or from AWS S3

SYNOPSIS
        load-runtime-parms [-h|--help]

DESCRIPTION
        This script is meant to be run from a container's "ENTRYPOINT"
        script to load configuration parameters and secrets from the
        environment, from files, and/or from AWS S3. Parameters are managed
        by the "parmdb" script.

        Incoming parameter values can be stored in files in one of two ways:
        in a file/object with a .cnf suffix, or in a file/object having the
        name of a parameter. In the case of a .cnf file, any number of
        parameter definitions appear in the file using shell-like
        "assignment" statements of the form "parmname=value". These files
        are loaded using "parmdb --load-assignments=file". In the case of
        files having parameter names, each file defines one parameter, and the
        entire file content defines the parameter value; these files are
        loaded using "parmdb --load-file=file". Refer to the parmdb script
        for more details.

        When load-runtime-parms runs, it first checks the environment for the PARM_DB and
        RUN_ENV environment variables. PARM_DB MUST be set.

        If the RUN_ENV environment variable is set and a file called
        "./${RUN_ENV}.cnf" is found, the file is assumed to contain default
        parameters assignments; "parmdb --load-assignments" is used to load
        these defaults from the file.

        load-runtime-parms then checks the environment for defined "parmdb" parameters
        using "parmdb --load-env". Note that if the AWS's Parameter Store is
        used to inject parameters, they will generally be defined via the
        environment; this is the recommended way to inject secrets into a
        service running on AWS.

        Next, if the environment variable (or parameter) AWS_S3_BUCKET is
        defined, parameters are assumed to be stored on Amazon S3 under the
        given bucket name. All files in the $AWS_S3_BUCKET bucket are
        recursively copied to ${SECRETS_DIR}//s3/.

        Note that the ${SECRETS_DIR} directory is generally assumed to be part
        of a non-persistent file-system, and is expected to be available even
        in containers that run in environments without persistent volume
        support (such as AWS ECS Fargate).

        Whether or not files are downloaded from S3, parameters are next loaded
        from the ${SECRETS_DIR} directory and the ${SECRETS_DIR}/${APPNAME}
        tree.


ENVIRONMENT
      PARM_DB
          The directory containing the parmdb "object database". This is
          required.

      RUN_ENV
          The runtime/deployment environment (e.g. dev, prod, etc.). The
          load-runtime-parms script will look for a file called "./${RUN_ENV}.cnf"
          when it starts. While not required, this should generally be set.

      SECRETS_DIR
          A directory containing secrets and downloaded runtime parameter
          definitions. This is required, and can be an environment variable
          or a parmdb parameter.

      APPNAME
          The name of the application being configured. This is required, and
          can be an environment variable or a parmdb parameter.

      AWS_S3_BUCKET
          If defined and not empty, the name of an Amazon S3 bucket containing
          parameters to download, which should be of the form "s3://<bucket>"
          or "s3://<bucket>/<prefix>". This is optional, and can be an
          environment variabe or a parmdb parameter.

      AWS_ACCESS_KEY_ID
      AWS_SECRET_ACCESS_KEY
          These are optional unless a AWS_S3_BUCKET is defined, in which case
          they are used to authenticate the AWS cli.

      AWS_DEFAULT_REGION
      AWS_DEFAULT_OUTPUT
          These are ignored unless a AWS_S3_BUCKET is defined, in which case
          they specify the region and output format for the aws cli.

```

```text
NAME
    buildinfo - Collect container build information

SYNOPSIS
    

DESCRIPTION
    Print a list of "official" installed software, including the output
    of "uname -mvr", the distro version, and all packages reported by the
    package manager.

    This is best run from a Dockerfile after all software has been installed
    for an image.

FILES
    /etc/buildinfo/kernel_release
    /etc/buildinfo/kernel_version
    /etc/buildinfo/machine
    /etc/buildinfo/distro
    /etc/buildinfo/distro_release
    /etc/buildinfo/package_manager
    /etc/buildinfo/packages
        Information is stored in these files. Names are self-explanatory.

```

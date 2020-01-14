```text
NAME
        random - Generate random string of characters in base64 alphabet

SYNOPSIS
        random [bytes]
        random -h|--help

DESCRIPTION
        This script prints a random string of characters from the set
        [a-zA-Z0-9+/], optionally with a given number of bytes of random data
        (default 32).

        Note that the byte length is not the same as the length of the output
        string, since the random bytes are mapped to a 64-bit alphabet; the
        default length of the output string is 43 characters.

```

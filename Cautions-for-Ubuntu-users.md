In Open-COBOL-ESQL v1.3 or earlier, it is necessary to set the environment variable LD_PRELOAD to the path where libocesql.so is stored (e.g. /usr/local/lib/libocesql.so) while executing the COBOL program because the static linking fails.  

We will fix this problem as soon as possible. (See [#36](https://github.com/opensourcecobol/Open-COBOL-ESQL/issues/36))

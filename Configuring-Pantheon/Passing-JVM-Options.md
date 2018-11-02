# Passing JVM Options to Pantheon

You can pass JVM options to Pantheon to performs tasks such as attaching a debugging or configuring the garbage collector. 

Pantheon passes the contents of the `PANTHEON_OPTS` environmental variable to the JVM.  You can set standard JVM options in the `PANTHEON_OPTS` variable.  

For Bash-based executions, you can set the variable for only the scope of the program execution by setting it before starting Pantheon. For example:

```bash
PANTHEON_OPTS=-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=5005 bin/pantheon --rinkeby
```
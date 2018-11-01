

# FAQ

### My command line options are not working as I expected? 

Ensure quotes have not been automatically converted to smart quotes or hyphens combined if copying and pasting. 

### How do I customize my logging?

Pantheon uses Log4J for logging.  You can provide your own logging configuration via standard Log4J configuration mechanisms.  The following Log4J2 configuration is just the same as the [default configuration](https://github.com/PegaSysEng/pantheon/blob/master/pantheon/src/main/resources/log4j2.xml) except that the logging of stack traces for exceptions is elided.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Configuration status="INFO">
  <Properties>
    <Property name="root.log.level">INFO</Property>
  </Properties>

  <Appenders>
    <Console name="Console" target="SYSTEM_OUT">
      <PatternLayout pattern="%d{yyyy-MM-dd HH:mm:ss.SSSZZZ} | %t | %-5level | %c{1} | %msg %throwable{short.message}%n" />    </Console>
  </Appenders>
  <Loggers>
    <Root level="${sys:root.log.level}">
      <AppenderRef ref="Console" />
    </Root>
  </Loggers>
</Configuration>
```

  Once you have that file created you can set the environmental variable `LOG4J_CONFIGURATION_FILE` to the location of this modified configuration file.  You can also create your own [log4j2 configuration](https://logging.apache.org/log4j/2.x/manual/configuration.html) if you have more exacting requirements.

  For Bash based executions you can set the variable for just the scope of your program execution by setting it prior to the program invocation.  For example this command line sets the debug logging and launches pantheon loading the rinkeby test net.

```bash
LOG4J_CONFIGURATION_FILE=./debug.xml bin/pantheon --rinkeby`
```

### How do I pass JVM options to the executable?  For example, to attach a debugger or configure the garbage collector?

The standard scripts pass the contents of the environmental variable `PANTHEON_OPTS` to the JVM.  You can set standard JVM options in that variable.  If you are running in a bash-like environment you can add it to the execution of your program by setting it prior to the executable, like this:

```bash
PANTHEON_OPTS=-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=5005 bin/pantheon --rinkeby
```
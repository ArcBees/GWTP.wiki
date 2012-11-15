##Snippets and examples

##Injectable Logger
One can inject a logger into the constructor using this approach. The only down side is that the originating class has to be specified in the message. 

```Java
import java.util.logging.Level;
import java.util.logging.Logger;

/**
 * Custom GWT client side logger for ease of Gin Injection for logging within
 * any class. Inject this into any injectable constructor for use of logging in
 * class.
 */
public class MyLogger {
    public static Logger logger = Logger.getLogger(MyLogger.class.getName());

    public void log(Level level, String msg) {
        logger.log(level, msg);
    }

    public void log(Level level, String msg, Throwable e) {
        logger.log(level, msg, e);
    }

    public void info(String msg) {
        logger.info(msg);
    }

    public void warning(String msg) {
        logger.warning(msg);
    }

    public void severe(String msg) {
        logger.severe(msg);
    }
}
```
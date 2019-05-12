One of the questions that are asked many times is:

> I'm using `com.intellij.openapi.diagnostic.Logger`, but I can't see the messages anywhere.

The answer is simple: When you run/debug your plugin, then the log messages go into the log-file of the IDEA instance that runs your plugin. In development, this is the sandbox IDEA which is started by, e.g. Gradle.

The easiest way to see log-messages during development is to edit the "Run configuration" and go to the "Logs" tab. There, you add a new log-file and specify the location of the sandbox log-file. This location can easily be retrieved when you go to **Help | Show Log in File Manager**.
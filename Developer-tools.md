Every plugin developer will have to inspect the internals of IDEA at some point in his life. There is no way around it. Not everything is documented and the easiest way to understand things is to inspect/debug/dig-up how IDEA does it. Below is the list of things that can be considered crucial to successful plugin-development.

## Get IDEA's source code

If you are using Gradle, you can use `downloadSources = true` inside the `intellij` block and you will get the sources of your IntelliJ SDK automatically. Otherwise, you can simply clone or download the [IntelliJ repository](https://github.com/JetBrains/intellij-community) and attach it to your SDK in the project settings. If you use the git repository, make sure that you check out the tag that matches your IDEA version. (Also see ["What are the Community Sources?" in the FAQ](https://github.com/halirutan/intellij-sdk-docs/wiki/FAQ#what-are-the-community-sources).)

Now you have IDEA's code available during debugging and you can step into relevant portions. Additionally, you should always keep an eye on the call stack. It helps to understand when and why your methods are called and it always gives you a clue which classes are worth a look.

Furthermore, you can always navigate to a class or symbol by searching for it. You are looking for a utility class that prevents you from reinventing the wheel? Hit `Ctrl`+`N` and search for `com.intellij.*Util`. Most classes in IDEA that give you access to things (projects, files, documents, actions, etc.) are named `*Manager`. Search for it.

If you have found something that might be of interest, don't forget to look at the project toolwindow to see in which package it is in and what other classes are available. It happens far too often that you discover interesting things merely by reading through names of classes there.

## Use IDEA's internal mode

This will give you a whole bunch of tools in the "Tools | Internal Actions" menu. You can turn it on by

- Open "Help | Edit Custom Properties" 
- Paste `idea.is.internal=true` to the file
- Save it and restart

After that, you can use, e.g., "Tools | Internal Actions | UI | UI Inspector" to see live which classes are used by IDEA's toolwindows, buttons, editors, dialogs, etc. In addition, internal mode lets you inspect PSI structures (without using the PSIViewer plugin) by using "Tools | View PSI Structure".

An alternate approach to setting this flag is to add `-Didea.is.internal=true` to the "VM options" line in the Run Configuration ("Run | Edit Configurations...") for your plugin and gradle tasks.

## Attach the log-file of the sandbox to your run configuration

Run your plugin and in the sandbox IDEA you go to "Help | Show Log in Filemanager". Copy the location and open the Run Configurations dialog. You will see a "Logs" tab on the right side if you have selected your plugin run config and there, you create a new "Log files to be shown in console" with the location of the sandbox log file.
After that, when you run/debug your plugin, you will have the log file available in the Run toolwindow.
If you use log messages in your plugin, you will now be able to see them live during running/debugging your code.
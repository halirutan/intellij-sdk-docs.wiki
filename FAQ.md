# General

### Is there a chat-room for plugin developers?

Yes, there is a [Gitter chat room](https://gitter.im/IntelliJ-Plugin-Developers/Lobby). This chat is driven **by developers for developers** and is **not** officially maintained by JetBrains. It is a place to hang out, have fun, talk to fellow developers and, of course, discuss plugin-related topics. Please keep in mind:

1. We all work on different plugins which often touch vastly different parts of the IntelliJ API. We usually don't know the specific plugin you are working on, if it's a language plugin or if you are writing for IntelliJ IDEA, Android Studio, Webstorm, etc. Give enough details about your plugin, when you ask a question.
2. Remember, almost everyone in the chat is a hobby-plugin-developer like you and is hanging out in their free time. We just don't have an answer to every question, and often we can only give hints on how you might be able to dig up the required information. Certainly, you are not entitled to get an answer, but we a very friendly bunch and try our best to help you. 
3. Please keep cross-posting between the chat and the [official developers forum](https://intellij-support.jetbrains.com/hc/en-us/community/topics/200366979-IntelliJ-IDEA-Open-API-and-Plugin-Development) at a minimum and don't ask the same question on both places. However, if you come to chat to discuss a problem, some of the regular visitors might suggest that this question is better suited for the forum. Just don't use the chat to promote your questions on the forum or double post every issue at the same time.
4. We are glad that some JetBrains employees visit the chat regularly. They often provide valuable information unknown to even long-time plugin developers, and they help by directing problems to the right channels. However, they participate on a voluntary basis, and they are not required to be present. Please don't misuse their trust by directing every question at them. Be assured they will chime in if they know something.

### Is there a forum for plugin developers?

Yes, there is an official _plugin developer's_ forum on [JetBrains community support](https://intellij-support.jetbrains.com/hc/en-us/community/topics/200366979-IntelliJ-IDEA-Open-API-and-Plugin-Development).  This is actively monitored by JetBrains' staff.

### Where is the plugin SDK documentation?

The official SDK documentation is on [JetBrains web site](https://www.jetbrains.org/intellij/sdk/docs/welcome.html)

### Is there any other documentation you can recommend?

You might want to read [Antlr's plugin development notes](https://github.com/antlr/jetbrains/blob/master/doc/plugin-dev-notes.md)

### What are the "Community Sources?"

IntelliJ IDEA and all of JetBrains language editor sub-products (e.g. PyCharm, RubyMine, etc., including Google's Android Toolkit) are created using a base set of source code.  JetBrains makes this [available to the public as the open-source "Community Edition"](https://github.com/jetbrains/intellij-community) (a.k.a. CE).  This source code is invaluable for plugin developers because it is the definitive answer for "How is XXX done?"  It is particularly valuable because all of the source code for the Java language support is included.  That is: There is an example for how to create/use all of the functionality required in a language plugin.  It is recommended (almost required) that you obtain and inspect these sources as a first step to implementing any functionality.

To retrieve the sources, clone the [Community Edition Source code](https://github.com/jetbrains/intellij-community) to your local computer.  (`git clone --recurse-submodules https://github.com/jetbrains/intellij-community`)

It is not necessary (but it is advantageous) to build the community edition and run it.  To do so, [follow the instructions from the repository](https://github.com/JetBrains/intellij-community/blob/master/README.md).

When pulling sources, be sure to get all of the tags (`git fetch --tags origin`).  Each product release has a tag that matches it, and using them is how you guarantee that the sources match the product you are running: `git checkout idea/<version>` where version is the build number from the "About" dialog in IDEA.  (Otherwise, the debugger will often point to the wrong source lines.)

To use the CE sources along with the Ultimate Edition, simply add them to the Source Path of your SDK Settings (IDEA's menu: File->Project Structure...->SDKs->SourcePath).  Make sure you check out the right version!!  Note that if you use the CE sources with UE, debugging will be much harder; JetBrains reduces (mangles) the jar files so that variable names are changed and do not necessarily match those in the sources.  (This has been better recently, so your experience may vary.)

### Where do I find a list of extension points (EP)?

The file is located in the idea sources under [platform-resources/META-INF/LangExtensionPoints.xml](https://github.com/JetBrains/intellij-community/blob/master/platform/platform-resources/src/META-INF/LangExtensions.xml). If you already develop a plugin and have set up your IntelliJ SDK correctly, you can open your `plugin.xml`, navigate over any of the EP's you have already implemented and press `Ctrl+B` to jump directly to the file.

### Is there a way to parse a command-line?

Yes. Navigate to `com.intellij.execution.configurations.GeneralCommandLine` and inspect the package. Inside the `ParameterList` class there is a method `addParametersString` that does the job. Therefore, create a `ParamterList` object, call this method and access the parsed parameters through the API.

### Can I work with `plist` files found on Mac OS?

Yes. The IntelliJ framework ships with a third-party librarly `com.github.markusbernhardt.proxy.util.PListParser` that does the job.

### What are the possibilities to provide syntax coloring?

The IDE has several syntax colouring options: lexer, annotator, external annotator. Lexer is the fastest but also the most limited. It will syntax color the file immediately based on lexer-tokens. This is not as flexible as the annotator method, that works on the syntax tree (the PSI) but it needs to be fast because it occurs every time a file is modified. The annotator highlighting occurs after a short delay in typing.

The implementation is identical for all options, the only difference is how it is registered and when the IDE invokes it. For sizeable files, the lexer creates too much of a delay in typing response but does give the fastest syntax highlighting feedback.

The most common pattern is to implement a simple lexer-token based coloring and add more complex highlighting through annotators, that can inspect the PSI tree and make powerful deductions about the code.

### Are there any tips when I want to support libraries in my custom language?

Here are three hints I find useful [given by Alexander Zolotov]:

1. using LibraryImpl for non-java languages is usually not good solution.
    - external java-models like Gradle or Maven will rewrite your libraries
    - user can edit it via Project Structure and will break your language support
    - libraries of your language will be added in Java-classpath on running Java-applications and tests
    - you will get a serialized libraries in .idea/ which is not that you usually want to add to VCS
2. if you use LibraryImpl, you should add all stuff to SOURCES to make e.g. Find usages works, and to CLASSES to show all the stuff in Project View under External libraries node
3. Since 2017.1 (or 2017.2?) we have AdditionalLibraryRootsProvider which allows you to provide addition roots for code insight and adding under External libraries node in runtime. Persistence of these roots is on you.

### How can I restart IDEA from custom plugin?

Use

```java
com.intellij.openapi.application.ex.ApplicationEx#restart
```

# Working with PSI

### Where would I use a `LightElement`?

### What is a `SyntheticElement`?

### What is an `ElementManipulator` for?

For one, it is a unified way to handle `PsiElement` renaming. Instead of renaming an element, you request a manipulator for a `PsiElement` and then you feed it with the new text. One example is `com.intellij.lang.properties.references.PropertyReferenceBase#handleElementRename`

It also helps the injection-editor to change contents of injection host properly. So, it's a unified way to change contents of PsiElements and it's required for injection hosts.

# Debugging a plugin

### Is there a way to debug my plugin on AndroidStudio or other IntelliJ IDE's?

If you are using gradle, this is simple. Install e.g. AndroidStudio and use `intellij.alternativeIdePath` to point to its installation. A typical `intellij` section in `build.gradle` could then look like this

```
intellij {
    version = '2017.2.3'
    updateSinceUntilBuild = true
    pluginName = 'Key-Promoter-X'
    intellij.alternativeIdePath = '/Applications/Development/Android Studio.app'
}
```

### Is there a way to disable `ProcessCanceledException` when debugging a plugin?

Yes. Use the JVM parameter `-Didea.ProcessCanceledException=disabled`.  Note that there are some instances where the ProcessCanceledException is still thrown (such as when attempting to write on a background thread), but it will no longer be thrown due to timeout.  You can now happily stop at a breakpoint for any length of time.  However, you cannot cancel operations in progress, so it is not recommended to leave this set for normal debugging.

It is easiest to set this (along with `-Didea.is.internal=true`) in your run configurations.  It is convenient to make a copy of your run/debug configuration with and without the ProcessCanceledException so that you can switch between them effortlessly.  


# Working with the UI

## Where can I find information about good UI design

Please look at the [IntelliJ Platform UI Guidelines](https://jetbrains.github.io/ui/)

### Is it possible to create a temporary tool-window?

Yes. Please see [Tool Windows](http://www.jetbrains.org/intellij/sdk/docs/user_interface_components/tool_windows.html):

> The second method (temp tool window) involves simply calling `ToolWindowManager.registerToolWindow()` from your plugin code.

### How can I create a diff view/editor (server content on left side (read only), local file content on right side)?

The classes in the package `com.intellij.diff` are your friends. A minimal example could look like

```java
DocumentContent content1 = DiffContentFactory.getInstance().create("Some read-only server content");
DocumentContent content2 = DiffContentFactory.getInstance().createDocument(project, vFile);
DiffManager.getInstance().showDiff(project, new SimpleDiffRequest("My Diff", content1, content2, "Server version", "Local version"));
```


# Managing a plugin

### What version string should I for a pre-release?

Beside the usual versions like `172.123` you can add several strings and still get correct ordering of your versions. The implementation details about how versions are compared can be found in [com.intellij.util.text.VersionComparatorUtil](https://github.com/JetBrains/intellij-community/blob/master/platform/util/src/com/intellij/util/text/VersionComparatorUtil.java).
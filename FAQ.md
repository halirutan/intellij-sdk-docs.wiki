# General

## Is there a chat-room for plugin developers?

Yes, there is a [Gitter chat room](https://gitter.im/IntelliJ-Plugin-Developers/Lobby)

## Where do I find a list of extension points (EP)?

The file is located in the idea sources under [platform-resources/META-INF/LangExtensionPoints.xml](https://github.com/JetBrains/intellij-community/blob/master/platform/platform-resources/src/META-INF/LangExtensions.xml). If you already develop a plugin and have set up your IntelliJ SDK correctly, you can open your `plugin.xml`, navigate over any of the EP's you have already implemented and press `Ctrl+B` to jump directly to the file.

## Is there a way to parse a command-line?

Yes. Navigate to `com.intellij.execution.configurations.GeneralCommandLine` and inspect the package. Inside the `ParameterList` class there is a method `addParametersString` that does the job. Therefore, create a `ParamterList` object, call this method and access the parsed parameters through the API.

## Can I work with `plist` files found on Mac OS?

Yes. The IntelliJ framework ships with a third-party librarly `com.github.markusbernhardt.proxy.util.PListParser` that does the job.

## What are the possibilities to provide syntax coloring?

The IDE has several syntax colouring options: lexer, annotator, external annotator. Lexer is the fastest but also the most limited. It will syntax color the file immediately based on lexer-tokesn. This is not as flexible as the annotator method, that works on the syntax tree (the PSI) but it needs to be fast because it occurs every time a file is modified. The annotator highlighting occurs after a short delay in typing.

The implementation is identical for all options, the only difference is how it is registered and when the IDE invokes it. For sizeable files, the lexer creates too much of a delay in typing response but does give the fastest syntax highlighting feedback.

The most common pattern is to implement a simple lexer-token based coloring and add more complex highlighting, that need to inspect the PSI tree as annotators.